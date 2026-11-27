# Pre-commit, TFLint, Scanners and .gitignore

## `.pre-commit-config.yaml`

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
        args: [--unsafe]               # allow CloudFormation/OpenAPI custom tags
      - id: check-added-large-files
        args: [--maxkb=500]
      - id: check-merge-conflict
      - id: detect-private-key
      - id: mixed-line-ending

  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.96.1
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
        args:
          - --hook-config=--retry-once-with-cleanup=true
          - --tf-init-args=-backend=false
      - id: terraform_tflint
        args:
          - --args=--config=__GIT_WORKING_DIR__/.tflint.hcl
      - id: terraform_trivy
        args:
          - --args=--severity=HIGH,CRITICAL
          - --args=--skip-dirs="**/.terraform"
      # Optional: regenerate README inputs/outputs tables
      # - id: terraform_docs
      #   args: [--hook-config=--path-to-file=README.md]

  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
```

- `terraform_validate` with `-backend=false` runs without cloud credentials, so it works
  on laptops and in PR checks.
- Choose one IaC scanner (`terraform_trivy` or `terraform_checkov`). Suppress accepted
  findings inline with a justification (`#trivy:ignore:AVD-AWS-0089 reason`), never by
  disabling the hook.
- `gitleaks` (or `detect-secrets` with a reviewed `.secrets.baseline`) must be active.
  A commented-out secret scanner offers no protection.
- Pin every `rev`; update with `pre-commit autoupdate` in a dedicated PR.

Local setup:

```bash
pipx install pre-commit
pre-commit install
pre-commit run --all-files
```

In CI run `pre-commit run --all-files --show-diff-on-failure` on pull requests, with
`terraform`, `tflint` and the scanner installed through pinned setup actions.

## `.tflint.hcl`

```hcl
config {
  call_module_type = "local"
}

plugin "terraform" {
  enabled = true
  preset  = "recommended"
}

plugin "aws" {
  enabled = true
  version = "0.36.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}

rule "terraform_naming_convention" {
  enabled = true
  format  = "snake_case"
}

rule "terraform_documented_variables" { enabled = true }
rule "terraform_documented_outputs"   { enabled = true }
rule "terraform_typed_variables"      { enabled = true }
rule "terraform_unused_declarations"  { enabled = true }
rule "terraform_standard_module_structure" { enabled = true }

rule "aws_resource_missing_tags" {
  enabled = true
  tags    = ["Environment", "Project", "ManagedBy"]
}
```

- `aws_resource_missing_tags` understands provider `default_tags`, so tags set there
  satisfy the rule without repeating them per resource.
- The AWS ruleset validates enum-like values (instance types, engine names) that
  `terraform validate` cannot.
- Run `tflint --init` once (and in CI) to download plugins.

## `.gitignore` for Terraform repositories

```gitignore
# Local provider/module cache
**/.terraform/*

# State — always remote, never committed
*.tfstate
*.tfstate.*

# Plans can contain secrets
*.tfplan
tfplan
*.plan

# Crash logs
crash.log
crash.*.log

# Variable files that may hold secrets
*.auto.tfvars
secrets.tfvars
*.secret.tfvars

# Local overrides
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# CLI config
.terraformrc
terraform.rc
```

**Do commit** `.terraform.lock.hcl`. Ignoring it is a common mistake inherited from old
templates; without it, provider versions differ between machines and CI.

Decide explicitly whether non-secret `<env>.tfvars` files are committed (usual for
network CIDRs, sizes, flags) and keep secrets out of them. A committed tfvars file that
contains a private key or service account JSON must be treated as a leaked credential:
rotate it immediately, then purge history (see `terraform-aws-secrets-management`).

## Repository hygiene checks worth automating

| Check | How |
|---|---|
| No file names with leading/trailing spaces | `! git ls-files \| grep -E '(^\|/) \| $'` in CI |
| No `?ref=main` module sources | `grep -rn 'ref=main' --include=*.tf` fails the job |
| No unpinned providers | TFLint `terraform_required_providers` |
| README inputs/outputs up to date | `terraform_docs` hook |
