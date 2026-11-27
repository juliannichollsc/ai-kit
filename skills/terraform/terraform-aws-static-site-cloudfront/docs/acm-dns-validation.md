# ACM Certificates with DNS Validation

## Region rules

| Consumer | Certificate region |
|---|---|
| CloudFront distribution | **us-east-1**, always |
| API Gateway edge-optimized custom domain | us-east-1 |
| API Gateway regional custom domain, ALB, NLB TLS | same region as the resource |

If the workload runs outside us-east-1 and uses both CloudFront and a regional API, you
need two certificates for the same names — one per region. Model that explicitly with a
provider alias rather than duplicating a whole module call with a `region` argument.

```hcl
provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
}
```

## One wildcard per zone

```hcl
resource "aws_acm_certificate" "wildcard" {
  provider                  = aws.us_east_1
  domain_name               = local.base_domain          # e.g. staging.example.com
  subject_alternative_names = ["*.${local.base_domain}"]
  validation_method         = "DNS"

  lifecycle { create_before_destroy = true }
}
```

- A wildcard covers exactly **one** label: `*.example.com` matches `app.example.com` but
  not `api.app.example.com` nor the apex `example.com`. Add the apex as `domain_name` and
  deeper levels as explicit SANs only when needed.
- Prefer one wildcard certificate per zone and per region, shared by all distributions,
  over a certificate per application that repeats the same `*.domain` with a different
  SAN list. Overlapping certificates multiply validation records, renewals and drift.
- `create_before_destroy` lets you change SANs without taking the distribution offline:
  the new cert is issued and attached before the old one is deleted.
- ACM has a default quota of SANs per certificate; very long SAN lists are a design smell.

## Validation records

```hcl
resource "aws_route53_record" "cert_validation" {
  for_each = {
    for dvo in aws_acm_certificate.wildcard.domain_validation_options :
    dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }

  allow_overwrite = true      # apex and wildcard share the same validation CNAME
  zone_id         = var.hosted_zone_id
  name            = each.value.name
  type            = each.value.type
  ttl             = 60
  records         = [each.value.record]
}

resource "aws_acm_certificate_validation" "wildcard" {
  provider                = aws.us_east_1
  certificate_arn         = aws_acm_certificate.wildcard.arn
  validation_record_fqdns = [for r in aws_route53_record.cert_validation : r.fqdn]
}
```

Consumers must reference `aws_acm_certificate_validation.wildcard.certificate_arn`, not
`aws_acm_certificate.wildcard.arn`. That dependency makes Terraform wait until the cert
is `ISSUED`; attaching a `PENDING_VALIDATION` cert to CloudFront fails.

## Zones in another account

When the hosted zone lives in a central DNS account, add a provider alias that assumes a
narrowly scoped role there and put only the `aws_route53_record` resources on it:

```hcl
provider "aws" {
  alias  = "dns"
  region = "us-east-1"
  assume_role {
    role_arn = var.dns_account_role_arn   # route53:ChangeResourceRecordSets on one zone
  }
}

resource "aws_route53_record" "cert_validation" {
  provider = aws.dns
  # ...same as above
}
```

Grant that role access to the specific zone ARN and record types (`CNAME`, `A`, `AAAA`),
not `route53:*`. If CI cannot obtain DNS permissions at all, gate record creation behind
a boolean variable and output the required records so an operator can create them —
but make that the exception, not the default.

## Multiple zones in one certificate

A certificate can cover names in different hosted zones. Map each validation option to
its zone with a lookup instead of assuming a single `zone_id`:

```hcl
locals {
  zone_for = {
    "example.com"  = var.primary_zone_id
    "example.org"  = var.secondary_zone_id
  }
}

# inside the for_each value:
#   zone_id = local.zone_for[regex("[^.]+\\.[^.]+$", dvo.domain_name)]
```

Keep this rare; one certificate per zone is easier to reason about.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Validation hangs for > 30 min | Record created in the wrong zone, or NS delegation not in place |
| `InvalidViewerCertificate` on CloudFront | Certificate not in us-east-1, or not yet issued |
| Plan wants to replace the cert every run | SAN order or duplicated names; keep the list stable and unique |
| Duplicate record error on validation | Missing `allow_overwrite = true` for apex + wildcard pair |
