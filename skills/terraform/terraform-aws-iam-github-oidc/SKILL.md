---
name: terraform-aws-iam-github-oidc
description: >
  Keyless GitHub Actions → AWS authentication with OIDC, managed in Terraform:
  the OIDC provider, tightly scoped trust policies (aud + sub per repo and
  environment), separate plan and apply roles, and least-privilege deploy
  policies with scoped ARNs, PassRole conditions, and permission boundaries.
  Use when creating or reviewing IAM roles assumed by CI, deploy policies,
  or any trust policy that references token.actions.githubusercontent.com.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Terraform on AWS — GitHub Actions OIDC Roles

CI gets short-lived credentials by exchanging a GitHub-signed OIDC token for an
IAM role session. No access keys in repository secrets. The security of the whole
account then depends on **who is allowed to assume the role** (trust policy) and
**what the role can do** (permissions policy).

## Reference docs

| Topic | Read |
|---|---|
| `sub` claim formats, environment/branch/PR scoping, common trust mistakes | `docs/trust-policies.md` |
| Writing deploy policies: scoped ARNs, PassRole, boundaries, plan vs apply | `docs/least-privilege-deploy-policies.md` |

## 1. The OIDC provider (once per account)

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
  # AWS no longer relies on the thumbprint for this issuer. Recent 5.x provider
  # versions make thumbprint_list optional; older ones require a value.
}
```

Create it in a bootstrap/account stack, not in every application stack — there can be only one per URL per account. Other stacks look it up with `data "aws_iam_openid_connect_provider"`.

## 2. Trust policy: always constrain `aud` and `sub`

```hcl
data "aws_iam_policy_document" "apply_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:acme/infrastructure:environment:production"]
    }
  }
}
```

- `StringEquals` on an exact `sub` is the strongest form. Use `StringLike` only when you genuinely need a wildcard, and never with a wildcard on the repository segment.
- **Anti-pattern:** `sub = "repo:acme/*:*"` combined with `AdministratorAccess`. Any workflow in any repository of the organization — including a branch pushed by any contributor or a newly created repo — becomes an account administrator.
- Bind production apply to a GitHub **environment** (`environment:production`) that has required reviewers and branch restrictions. The approval gate then lives in GitHub, and AWS refuses tokens from jobs that didn't pass it.

## 3. Separate plan and apply roles

| Role | Trusted `sub` | Permissions |
|---|---|---|
| `tf-plan-<env>` | `repo:acme/infrastructure:pull_request` (+ branch refs) | `ReadOnlyAccess` + read/write on the state key + lock file |
| `tf-apply-<env>` | `repo:acme/infrastructure:environment:<env>` | Scoped deploy policy |
| `deploy-<service>-<env>` | `repo:acme/<service>:environment:<env>` | ECR push, ECS update-service, S3 sync for that service only |

Pull requests from forks cannot obtain OIDC tokens with `id-token: write` by default — keep it that way. A PR plan role must still be unable to change anything except the state lock.

Application repositories get their **own narrow role** (push this image, update this service) instead of borrowing the infrastructure role.

## 4. Permissions: no `service:*` on `Resource "*"`

```hcl
data "aws_iam_policy_document" "deploy_orders" {
  statement {
    sid       = "PushImage"
    actions   = ["ecr:BatchCheckLayerAvailability", "ecr:InitiateLayerUpload",
                 "ecr:UploadLayerPart", "ecr:CompleteLayerUpload", "ecr:PutImage"]
    resources = ["arn:aws:ecr:${var.aws_region}:${local.env.account_id}:repository/orders-*"]
  }
  statement {
    sid       = "EcrAuth"
    actions   = ["ecr:GetAuthorizationToken"]
    resources = ["*"]   # this action does not support resource scoping
  }
  statement {
    sid       = "RollService"
    actions   = ["ecs:UpdateService", "ecs:DescribeServices"]
    resources = ["arn:aws:ecs:${var.aws_region}:${local.env.account_id}:service/*/orders-*"]
  }
}
```

Scope by **name prefix** in ARNs (that's why the naming convention in `terraform-aws-foundations` matters). `Resource "*"` is acceptable only for actions that don't support resource-level permissions — comment why each time.

Full patterns (PassRole, role-creating roles, boundaries) in `docs/least-privilege-deploy-policies.md`.

## 5. Workflow side

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  apply:
    environment: production        # must match the sub in the trust policy
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_APPLY_ROLE_ARN }}
          aws-region: us-east-1
          role-session-name: gha-${{ github.run_id }}
```

Role ARNs are not secret; store them as environment **variables**, not secrets. See `terraform-ci-github-actions` for the full plan/apply pipeline.

## 6. Session hygiene

- `max_session_duration` of 1 hour is enough for most applies; raise only for long stacks.
- Set `role-session-name` to something traceable (run ID) so CloudTrail shows which run did what.
- Tag roles with `Purpose` and the trusted repo; review unused roles with IAM Access Analyzer's "unused access" findings.

## Checklist

- [ ] One OIDC provider per account, in a bootstrap stack
- [ ] Every trust policy checks `aud` **and** `sub`
- [ ] No wildcard on the repo segment of `sub`; no org-wide trust
- [ ] Apply roles bound to protected GitHub environments
- [ ] Plan role cannot mutate infrastructure
- [ ] No `AdministratorAccess`; no `service:*` with `Resource "*"`
- [ ] `iam:PassRole` restricted by ARN and `iam:PassedToService`
- [ ] Roles that create roles carry a permission boundary requirement
- [ ] Role ARNs in GitHub variables, never long-lived access keys in secrets
