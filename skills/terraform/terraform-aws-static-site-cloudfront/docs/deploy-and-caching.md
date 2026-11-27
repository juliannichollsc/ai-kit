# Frontend Deploy and Caching

Terraform owns the bucket and distribution. It does **not** upload build artifacts:
the application pipeline does, using outputs published by the infrastructure stack.

## Contract between infra and app pipeline

```hcl
resource "aws_ssm_parameter" "web_bucket" {
  name  = "/web/${terraform.workspace}/bucket-name"
  type  = "String"
  value = aws_s3_bucket.web.bucket
}

resource "aws_ssm_parameter" "web_distribution" {
  name  = "/web/${terraform.workspace}/distribution-id"
  type  = "String"
  value = aws_cloudfront_distribution.web.id
}
```

The pipeline reads these parameters at deploy time. Never hard-code bucket names or
distribution IDs in the frontend repository.

## Cache-control strategy

Modern bundlers emit content-hashed filenames (`main.3f9a1c.js`). Their content never
changes for a given name, so they can be cached forever. `index.html` references those
names and must always be revalidated.

| Files | `Cache-Control` | Why |
|---|---|---|
| Hashed assets (`*.js`, `*.css`, fonts, images under `assets/`) | `public, max-age=31536000, immutable` | Name changes when content changes |
| `index.html` | `no-cache` | Browser revalidates; picks up new hashes immediately |
| `manifest.json`, `robots.txt`, service worker | `no-cache` | Must not be pinned to an old version |

`no-cache` does not mean "do not store"; it means "revalidate before use". Use
`no-store` only for content that must never be persisted.

## Deploy job (GitHub Actions)

```yaml
deploy:
  runs-on: ubuntu-latest
  environment: ${{ inputs.environment }}
  permissions:
    id-token: write
    contents: read
  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with: { node-version: 20, cache: npm }
    - run: npm ci && npm run build

    - uses: aws-actions/configure-aws-credentials@v4
      with:
        role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
        aws-region: ${{ vars.AWS_REGION }}

    - name: Resolve targets
      run: |
        ENV=${{ inputs.environment }}
        echo "BUCKET=$(aws ssm get-parameter --name /web/$ENV/bucket-name --query Parameter.Value --output text)" >> "$GITHUB_ENV"
        echo "DIST_ID=$(aws ssm get-parameter --name /web/$ENV/distribution-id --query Parameter.Value --output text)" >> "$GITHUB_ENV"

    - name: Upload immutable assets
      run: |
        aws s3 sync dist/ "s3://$BUCKET/" --delete \
          --exclude "index.html" --exclude "manifest.json" \
          --cache-control "public, max-age=31536000, immutable"

    - name: Upload entry points
      run: |
        aws s3 cp dist/index.html "s3://$BUCKET/index.html" --cache-control "no-cache"
        [ -f dist/manifest.json ] && aws s3 cp dist/manifest.json "s3://$BUCKET/manifest.json" --cache-control "no-cache" || true

    - name: Invalidate entry points
      run: |
        aws cloudfront create-invalidation --distribution-id "$DIST_ID" \
          --paths "/index.html" "/manifest.json" "/"
```

Order matters: upload hashed assets first, `index.html` last. A user loading the page
mid-deploy then never receives an `index.html` that points to assets not yet uploaded.

## `--delete` and rollbacks

`sync --delete` removes old hashed files. Users with an old `index.html` still open may
then 404 on lazy-loaded chunks. Options:

- Skip `--delete` and expire stale objects with a lifecycle rule after N days.
- Keep the previous release's assets for one deploy cycle.
- Enable bucket versioning so a rollback is a re-upload of the previous `index.html`.

## Invalidation cost

The first 1,000 invalidation paths per month are free; a wildcard `/*` counts as one
path but evicts everything, forcing a cold cache. With hashed assets you only need to
invalidate entry points.

## Least-privilege deploy role

The deploy role (see `terraform-aws-iam-github-oidc`) needs only:

- `s3:ListBucket` on the bucket, `s3:PutObject` / `s3:DeleteObject` on `bucket/*`
- `cloudfront:CreateInvalidation` on the distribution ARN
- `ssm:GetParameter` on `/web/<env>/*`

It must not be able to modify the bucket policy or the distribution configuration.

## Verifying a deploy

```bash
curl -sI https://staging.example.com/ | grep -i -E 'cache-control|x-cache|strict-transport'
curl -sI https://staging.example.com/assets/main.3f9a1c.js | grep -i cache-control
curl -s -o /dev/null -w '%{http_code}\n' https://staging.example.com/some/client/route
```

Expect `no-cache` on the root, `immutable` on assets, `200` on client-side routes, and
an HSTS header from the security headers policy.
