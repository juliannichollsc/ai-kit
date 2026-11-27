# VPC Endpoints for Private Workloads

## Gateway vs interface

| Type | Services | Cost | How it attaches |
|---|---|---|---|
| Gateway | S3, DynamoDB only | Free | Route table entries |
| Interface (PrivateLink) | Most other AWS APIs | Hourly per AZ + per GB | ENI in each subnet, needs an SG |

Interface endpoints are billed **per endpoint per AZ**. Nine endpoints in two AZs are eighteen ENI-hours every hour — in a small dev account that can exceed the NAT Gateway it was meant to replace. Add what workloads need, not a catalogue.

## What ECS Fargate in private subnets needs (no NAT)

| Endpoint | Why |
|---|---|
| `com.amazonaws.<region>.ecr.api` | Image manifest / auth token |
| `com.amazonaws.<region>.ecr.dkr` | Docker registry API |
| `com.amazonaws.<region>.s3` (gateway) | ECR stores image layers in S3 |
| `com.amazonaws.<region>.logs` | `awslogs` log driver |
| `com.amazonaws.<region>.secretsmanager` | Task `secrets` from Secrets Manager |
| `com.amazonaws.<region>.ssm` | Task `secrets` from SSM, SSM-managed hosts |

Add on demand:

| Endpoint | When |
|---|---|
| `sqs`, `sns`, `events` | Services publish/consume messages |
| `dynamodb` (gateway) | Any DynamoDB access — free, always add |
| `ssmmessages`, `ec2messages` | Session Manager to EC2 without NAT |
| `kms` | Customer-managed keys used directly by the app |
| `ecs`, `ecs-agent`, `ecs-telemetry` | Only for ECS on EC2 instances, not Fargate |

Missing endpoint symptom: tasks stuck in `PENDING` then `STOPPED` with `CannotPullContainerError` or `ResourceInitializationError: unable to retrieve secret`.

## Implementation

```hcl
locals {
  interface_endpoints = toset(["ecr.api", "ecr.dkr", "logs", "secretsmanager", "ssm"])
}

resource "aws_security_group" "endpoints" {
  name   = "vpc-endpoints-${local.name_suffix}"
  vpc_id = aws_vpc.this.id
}

resource "aws_vpc_security_group_ingress_rule" "endpoints_https" {
  security_group_id = aws_security_group.endpoints.id
  cidr_ipv4         = aws_vpc.this.cidr_block   # endpoints are the one place a VPC CIDR rule is reasonable
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
  description       = "HTTPS to AWS APIs from inside the VPC"
}

resource "aws_vpc_endpoint" "interface" {
  for_each            = local.interface_endpoints
  vpc_id              = aws_vpc.this.id
  service_name        = "com.amazonaws.${var.aws_region}.${each.key}"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id
  security_group_ids  = [aws_security_group.endpoints.id]
  private_dns_enabled = true
  tags                = { Name = "${each.key}-${local.name_suffix}" }
}

resource "aws_vpc_endpoint" "gateway" {
  for_each          = toset(["s3", "dynamodb"])
  vpc_id            = aws_vpc.this.id
  service_name      = "com.amazonaws.${var.aws_region}.${each.key}"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = concat(aws_route_table.private[*].id, aws_route_table.database[*].id)
  tags              = { Name = "${each.key}-${local.name_suffix}" }
}
```

Notes:

- `private_dns_enabled = true` makes the standard SDK hostname resolve to the endpoint — no app config change. Requires `enable_dns_hostnames` and `enable_dns_support` on the VPC.
- Use `for_each` over a set, not `count`, so removing one endpoint does not shift and recreate the others.
- A common mistake is placing interface endpoints in only one subnet. Put them in every private subnet that hosts workloads, otherwise cross-AZ traffic is billed and an AZ outage takes down API access.
- Endpoint policies can restrict which buckets/secrets are reachable through the endpoint — useful for data-exfiltration controls in production.

## Cost-driven toggles

```hcl
variable "environments" {
  type = map(object({
    # ...
    single_nat_gateway   = bool   # true in dev, false in prod
    interface_endpoints  = list(string)
  }))
}
```

Keep the endpoint list per environment in the env map so dev can run lean while production gets the full set for resilience and private traffic.
