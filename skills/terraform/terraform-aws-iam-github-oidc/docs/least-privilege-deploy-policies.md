# Least-Privilege Deploy Policies

## Write policies with `aws_iam_policy_document`

Prefer the data source over `jsonencode({...})` heredocs: it validates structure,
supports `dynamic` statements, and produces a stable, sorted JSON (fewer spurious diffs).

```hcl
locals {
  arn_prefix = "arn:aws:%s:${var.aws_region}:${local.env.account_id}"
  project    = "orders"
}

data "aws_iam_policy_document" "serverless_deploy" {
  statement {
    sid     = "Functions"
    actions = ["lambda:CreateFunction", "lambda:UpdateFunctionCode",
               "lambda:UpdateFunctionConfiguration", "lambda:GetFunction",
               "lambda:DeleteFunction", "lambda:TagResource",
               "lambda:AddPermission", "lambda:RemovePermission"]
    resources = ["${format(local.arn_prefix, "lambda")}:function:${local.project}-*"]
  }

  statement {
    sid       = "Stacks"
    actions   = ["cloudformation:*"]
    resources = ["${format(local.arn_prefix, "cloudformation")}:stack/${local.project}-*/*"]
  }

  statement {
    sid       = "Queues"
    actions   = ["sqs:CreateQueue", "sqs:DeleteQueue", "sqs:GetQueueAttributes",
                 "sqs:SetQueueAttributes", "sqs:TagQueue"]
    resources = ["${format(local.arn_prefix, "sqs")}:${local.project}-*"]
  }
}
```

A wildcard **action** inside a narrowly scoped **resource** (`cloudformation:*` on one stack prefix) is far safer than a narrow action on `Resource "*"`.

## Patterns by risk

### `iam:PassRole`

Without conditions, PassRole lets the caller hand any role in the account — including admin roles — to a service it controls.

```hcl
statement {
  sid       = "PassExecutionRoles"
  actions   = ["iam:PassRole"]
  resources = ["arn:aws:iam::${local.env.account_id}:role/${local.project}-*"]
  condition {
    test     = "StringEquals"
    variable = "iam:PassedToService"
    values   = ["ecs-tasks.amazonaws.com", "lambda.amazonaws.com"]
  }
}
```

### Roles that create roles → permission boundary

A deploy role allowed `iam:CreateRole` + `iam:AttachRolePolicy` can create an admin role and assume it. Require a boundary on everything it creates:

```hcl
statement {
  sid       = "CreateBoundedRoles"
  actions   = ["iam:CreateRole", "iam:PutRolePolicy", "iam:AttachRolePolicy",
               "iam:DetachRolePolicy", "iam:DeleteRolePolicy"]
  resources = ["arn:aws:iam::${local.env.account_id}:role/${local.project}-*"]
  condition {
    test     = "StringEquals"
    variable = "iam:PermissionsBoundary"
    values   = [aws_iam_policy.workload_boundary.arn]
  }
}

statement {
  sid       = "NoBoundaryTampering"
  effect    = "Deny"
  actions   = ["iam:DeleteRolePermissionsBoundary", "iam:PutRolePermissionsBoundary",
               "iam:CreatePolicyVersion", "iam:DeletePolicy", "iam:SetDefaultPolicyVersion"]
  resources = [aws_iam_policy.workload_boundary.arn, "arn:aws:iam::${local.env.account_id}:role/*"]
}
```

The boundary itself caps what any created role can ever do (e.g. only the project's queues, tables, buckets, and logs).

### Secrets and parameters

```hcl
statement {
  actions   = ["ssm:GetParameter", "ssm:GetParameters", "ssm:GetParametersByPath"]
  resources = ["${format(local.arn_prefix, "ssm")}:parameter/${local.project}/${terraform.workspace}/*"]
}
statement {
  actions   = ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"]
  resources = ["${format(local.arn_prefix, "secretsmanager")}:secret:${local.project}/${terraform.workspace}/*"]
}
```

Path-structured names (`/<project>/<env>/...`) are what make this scoping possible — see the naming table in `terraform-aws-foundations`.

### Tag-based scoping

For services whose ARNs can't be predicted, combine `aws:ResourceTag/Project` on existing resources with `aws:RequestTag/Project` on creation:

```hcl
condition {
  test     = "StringEquals"
  variable = "aws:RequestTag/Project"
  values   = [local.project]
}
```

## Plan role vs apply role

| | Plan | Apply |
|---|---|---|
| AWS reads | `ReadOnlyAccess` (or `ViewOnlyAccess` + needed `Describe*/Get*`) | Same |
| State bucket | `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` on `<key>` and `<key>.tflock` | Same |
| Secret values | **Deny** `secretsmanager:GetSecretValue` where data sources don't need it | As needed |
| Mutations | None | Scoped deploy policy |

The plan role needs `PutObject`/`DeleteObject` only for the lock file (`use_lockfile = true` writes `<key>.tflock`).

## Infrastructure role: when broad access is unavoidable

A root infrastructure stack that creates VPCs, IAM, and every service genuinely needs wide permissions. Contain it instead of pretending:

1. Trust it only from the infrastructure repo's protected `production` environment.
2. Attach an explicit **Deny** for the highest-risk actions it never needs: `organizations:*`, `account:*`, `iam:CreateUser`, `iam:CreateAccessKey`, CloudTrail stop/delete, deleting the state bucket.
3. Use SCPs at the organization level for guardrails no role in the account may bypass.
4. Alert on its use outside the CI session name pattern (CloudTrail + EventBridge rule).

## Review checklist for any policy

- [ ] Every `Resource "*"` has a comment naming the action that requires it
- [ ] No `iam:*`, `sts:*`, `kms:*`, `organizations:*`
- [ ] `iam:PassRole` has ARN scope + `iam:PassedToService`
- [ ] Role creation requires a permission boundary and denies boundary removal
- [ ] Secrets/parameters scoped to `/<project>/<env>/*`
- [ ] Policy passes `aws accessanalyzer validate-policy` with no security warnings
