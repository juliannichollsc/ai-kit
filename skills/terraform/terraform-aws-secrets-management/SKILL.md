---
name: terraform-aws-secrets-management
description: >
  How secrets flow through Terraform on AWS without ever landing in git:
  generated credentials (random_password → Secrets Manager → ECS secrets),
  third-party credentials set out-of-band (SSM SecureString placeholders),
  CI-held credentials via TF_VAR_ from GitHub environment secrets, state
  protection, Secrets Manager vs SSM choice, and secret scanning. Use when
  adding any credential, API key, token, certificate, or private key to an
  AWS stack, reviewing tfvars/variables, or responding to a leaked secret.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Terraform on AWS — Secrets Management

## Reference docs

| Topic | Read |
|---|---|
| End-to-end flows: generated, third-party, CI-provided, push-notification keys | `docs/secret-flows.md` |
| A secret was committed or exposed — what to do, in order | `docs/leak-response.md` |

## 1. Rules that are never negotiable

1. **No secret in `variables.tf` defaults.** A `default = "..."` password is a committed password, regardless of `sensitive = true`.
2. **No committed `*.tfvars` containing secrets.** Private keys, service-account JSON, SMTP app passwords — none of them belong in the repo. Add `*.auto.tfvars` and `secrets.tfvars` to `.gitignore`; keep non-secret tfvars (CIDRs, sizes) committed.
3. **No plaintext credentials in an ECS task definition `environment` block.** Task definitions are readable by anyone with `ecs:DescribeTaskDefinition` and shown in the console. Use `secrets`.
4. **No secret values rendered into config files or env vars at plan time** (e.g. templating a password into a collector YAML passed as an env var). Reference the secret at runtime instead.
5. **Scanning runs before commit and in CI** (`gitleaks` or `detect-secrets`, see `terraform-ci-github-actions`).

## 2. `sensitive = true` is redaction, not protection

```hcl
variable "partner_api_key" {
  description = "Partner API key. Supplied via TF_VAR_partner_api_key from CI."
  type        = string
  sensitive   = true     # hidden from plan/apply output
  nullable    = false    # no default: missing value fails fast
}
```

The value is still written **in plaintext to the state file**. Everything that reads `random_password.result`, a secret version, or a sensitive variable ends up there. Therefore:

- State bucket: SSE-KMS, versioning, Block Public Access, bucket policy restricting `GetObject` to the CI roles and a break-glass admin role.
- Never `terraform state pull > file` on a laptop and leave it around.
- Prefer designs where Terraform **creates the container** (secret, parameter) but **never sees the value** (§4).

Terraform 1.10+ adds **ephemeral** values (`ephemeral = true` variables, `ephemeral` resources) that are never persisted to plan or state; 1.11+ adds **write-only arguments** (e.g. `secret_string_wo` on `aws_secretsmanager_secret_version`, `password_wo` on `aws_db_instance` in recent AWS provider 5.x). Use them where your provider version supports them — check the resource docs before relying on it.

## 3. Generated secrets: random_password → Secrets Manager → ECS

```hcl
resource "random_password" "jwt_secret" {
  length  = 48
  special = false
}

resource "aws_secretsmanager_secret" "app" {
  name                    = "orders/${terraform.workspace}/app"
  recovery_window_in_days = local.is_prod ? 30 : 0
}

resource "aws_secretsmanager_secret_version" "app" {
  secret_id = aws_secretsmanager_secret.app.id
  secret_string = jsonencode({
    JWT_SECRET  = random_password.jwt_secret.result
    DB_PASSWORD = module.orders_db.master_password
    DB_HOST     = module.orders_db.address
  })
}
```

In the container definition, reference individual JSON keys:

```hcl
secrets = [
  { name = "JWT_SECRET",  valueFrom = "${aws_secretsmanager_secret.app.arn}:JWT_SECRET::" },
  { name = "DB_PASSWORD", valueFrom = "${aws_secretsmanager_secret.app.arn}:DB_PASSWORD::" },
]
```

Format: `<secret-arn>:<json-key>:<version-stage>:<version-id>` — empty trailing fields mean `AWSCURRENT`. The **task execution role** needs `secretsmanager:GetSecretValue` on that ARN (and `kms:Decrypt` if using a CMK). Details in `terraform-aws-ecs-fargate-service`.

`recovery_window_in_days = 0` deletes immediately and lets you recreate the same name — fine in dev, dangerous in production where a mistaken destroy should be recoverable.

## 4. Third-party credentials: placeholder + ignore_changes

Terraform owns the parameter's existence, name, KMS key, and tags. A human or a rotation job owns the value.

```hcl
resource "aws_ssm_parameter" "partner" {
  for_each = toset(["client-id", "client-secret", "refresh-token"])

  name  = "/orders/${terraform.workspace}/partner/${each.key}"
  type  = "SecureString"
  value = "CHANGE_ME"           # placeholder, never the real value

  lifecycle {
    ignore_changes = [value]    # real value set out-of-band survives every apply
  }
}
```

Set the real value once: `aws ssm put-parameter --name ... --type SecureString --overwrite --value file://value.txt`. Without `ignore_changes`, the next apply silently resets production credentials to the placeholder.

## 5. Secrets Manager or SSM Parameter Store?

| Need | Choose |
|---|---|
| Multiple related values (DB host/user/password) as one JSON | Secrets Manager |
| Automatic rotation (RDS, custom Lambda) | Secrets Manager |
| Cross-account sharing via resource policy | Secrets Manager |
| Single values, config + secrets mixed, hierarchy reads by path | SSM SecureString |
| Large volume of values on a tight budget | SSM (standard tier is free) |
| Non-secret config (bucket names, URLs, queue ARNs) | SSM `String` |

Both integrate with ECS `secrets`. Pick one per project and be consistent.

## 6. Credentials only CI should hold

For values that can't be generated and must be applied by Terraform (e.g. a provider's service-account JSON for a push-notification platform), store them in a **GitHub environment secret** and inject as `TF_VAR_*`:

```yaml
- name: Terraform apply
  env:
    TF_VAR_push_service_account_json: ${{ secrets.PUSH_SERVICE_ACCOUNT_JSON }}
  run: terraform apply -input=false tfplan
```

Environment-scoped secrets are released only to jobs that passed that environment's protection rules. Full flow in `docs/secret-flows.md`.

## 7. Least privilege on read

- Execution role: `GetSecretValue` only on the service's own secret ARNs.
- Task role (application code): usually no secret access at all if everything comes via `secrets`.
- Use path naming `/<project>/<env>/...` so IAM can scope with one wildcard (see `terraform-aws-iam-github-oidc`).

## Checklist

- [ ] `grep -rn 'default *= *"' variables.tf` shows no credentials
- [ ] No secret-bearing `*.tfvars` tracked by git
- [ ] Task definitions use `secrets`, not `environment`, for every credential
- [ ] Generated secrets via `random_password` → Secrets Manager
- [ ] Out-of-band values use placeholder + `ignore_changes = [value]`
- [ ] `recovery_window_in_days = 0` only outside production
- [ ] State bucket encrypted and access-restricted
- [ ] gitleaks/detect-secrets in pre-commit and CI
