---
name: terraform-aws-static-site-cloudfront
description: >
  Host a static site or SPA (React, Angular, Vue, Stencil) on a private S3 bucket
  behind CloudFront with Origin Access Control, an ACM certificate in us-east-1,
  Route53 aliases, SPA routing, security headers and cache-aware CI deploys. Use
  when creating or reviewing frontend hosting, CloudFront distributions, OAC
  bucket policies, ACM certificates for CloudFront, or frontend deploy pipelines.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Static Site on S3 + CloudFront

Builds on `terraform-aws-foundations` (providers, `local.env`, naming). The bucket is
never public: only the CloudFront distribution may read it.

## Reference docs

| Topic | Read |
|---|---|
| ACM in us-east-1, DNS validation, wildcard strategy | `docs/acm-dns-validation.md` |
| CI deploy, cache-control headers, invalidations | `docs/deploy-and-caching.md` |

## 1. Private bucket

```hcl
resource "aws_s3_bucket" "web" {
  bucket = "acme-web-${terraform.workspace}"
}

resource "aws_s3_bucket_public_access_block" "web" {
  bucket                  = aws_s3_bucket.web.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_ownership_controls" "web" {
  bucket = aws_s3_bucket.web.id
  rule { object_ownership = "BucketOwnerEnforced" }   # ACLs disabled
}

resource "aws_s3_bucket_server_side_encryption_configuration" "web" {
  bucket = aws_s3_bucket.web.id
  rule {
    apply_server_side_encryption_by_default { sse_algorithm = "AES256" }
  }
}
```

Do **not** enable S3 static website hosting: the website endpoint is HTTP-only and
cannot use OAC. Use the bucket's regional REST endpoint as origin.

## 2. Origin Access Control (not legacy OAI)

```hcl
resource "aws_cloudfront_origin_access_control" "web" {
  name                              = "web-${terraform.workspace}"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}
```

OAI is legacy: it does not support SSE-KMS or all regions. Use OAC for new work and
migrate OAI distributions when touched.

## 3. Distribution

```hcl
data "aws_cloudfront_cache_policy" "optimized" { name = "Managed-CachingOptimized" }
data "aws_cloudfront_response_headers_policy" "security" { name = "Managed-SecurityHeadersPolicy" }

resource "aws_cloudfront_distribution" "web" {
  enabled             = true
  is_ipv6_enabled     = true
  default_root_object = "index.html"
  aliases             = [local.web_domain]
  price_class         = "PriceClass_100"

  origin {
    origin_id                = "s3-web"
    domain_name              = aws_s3_bucket.web.bucket_regional_domain_name
    origin_access_control_id = aws_cloudfront_origin_access_control.web.id
  }

  default_cache_behavior {
    target_origin_id           = "s3-web"
    viewer_protocol_policy     = "redirect-to-https"
    allowed_methods            = ["GET", "HEAD", "OPTIONS"]
    cached_methods             = ["GET", "HEAD"]
    compress                   = true
    cache_policy_id            = data.aws_cloudfront_cache_policy.optimized.id
    response_headers_policy_id = data.aws_cloudfront_response_headers_policy.security.id
  }

  # SPA routing: unknown paths return the app shell (see section 5)
  custom_error_response {
    error_code         = 403
    response_code      = 200
    response_page_path = "/index.html"
  }
  custom_error_response {
    error_code         = 404
    response_code      = 200
    response_page_path = "/index.html"
  }

  viewer_certificate {
    acm_certificate_arn      = aws_acm_certificate_validation.wildcard.certificate_arn
    ssl_support_method       = "sni-only"
    minimum_protocol_version = "TLSv1.2_2021"
  }

  restrictions {
    geo_restriction { restriction_type = "none" }
  }
}
```

Prefer managed cache/headers policies; write a custom one only to add a CSP.

## 4. Bucket policy scoped to this distribution

```hcl
data "aws_iam_policy_document" "web" {
  statement {
    sid       = "AllowCloudFrontRead"
    actions   = ["s3:GetObject"]
    resources = ["${aws_s3_bucket.web.arn}/*"]
    principals {
      type        = "Service"
      identifiers = ["cloudfront.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "AWS:SourceArn"
      values   = [aws_cloudfront_distribution.web.arn]
    }
  }
}

resource "aws_s3_bucket_policy" "web" {
  bucket = aws_s3_bucket.web.id
  policy = data.aws_iam_policy_document.web.json
}
```

Without the `AWS:SourceArn` condition, any distribution in any account could read the
bucket. Prefer `aws_iam_policy_document` over inline `jsonencode` for validation and diffs.

## 5. SPA routing: error responses vs CloudFront Function

`custom_error_response` is simple but applies to the whole distribution: a real 404 on
an `/assets/*` file also returns `index.html` with status 200, and a mixed API origin
would have its errors masked. When the distribution has multiple origins, rewrite
extension-less paths with a viewer-request CloudFront Function instead:

```js
function handler(event) {
  var req = event.request;
  if (!req.uri.includes('.')) { req.uri = '/index.html'; }
  return req;
}
```

## 6. DNS aliases

```hcl
resource "aws_route53_record" "web" {
  for_each = toset(["A", "AAAA"])
  zone_id  = var.hosted_zone_id
  name     = local.web_domain
  type     = each.value
  alias {
    name                   = aws_cloudfront_distribution.web.domain_name
    zone_id                = aws_cloudfront_distribution.web.hosted_zone_id
    evaluate_target_health = false
  }
}
```

Expose `distribution_id` and `bucket_name` as outputs (or SSM parameters) so the
frontend pipeline can deploy without reading Terraform state.

## Checklist

- [ ] Bucket private: BPA on, `BucketOwnerEnforced`, SSE, no website hosting
- [ ] OAC (sigv4, always) — no OAI on new distributions
- [ ] Bucket policy restricted by `AWS:SourceArn` to this distribution
- [ ] ACM cert from the `us_east_1` provider alias, validated via DNS
- [ ] `redirect-to-https`, TLSv1.2_2021+, managed cache + security headers policies
- [ ] SPA routing chosen consciously (error responses vs function)
- [ ] A and AAAA aliases when IPv6 is enabled
- [ ] Deploy sets cache-control per file type and invalidates `index.html`
