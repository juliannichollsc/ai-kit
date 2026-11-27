---
name: terraform-aws-networking
description: >
  VPC design for container and serverless workloads on AWS with Terraform:
  public/private/database subnet tiers across AZs, non-overlapping CIDRs per
  environment, NAT vs VPC endpoints, security groups that reference security
  groups, an SSM Session Manager bastion, and private Route 53 zones. Use when
  creating or reviewing a VPC, subnets, endpoints, bastion hosts, security
  groups, or internal DNS.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Terraform on AWS — Networking

Assumes the conventions in `terraform-aws-foundations` (`local.env`, default tags, naming).

## Reference docs

| Topic | Read |
|---|---|
| Which endpoints ECS/Lambda in private subnets need, gateway vs interface cost | `docs/vpc-endpoints.md` |
| SSM bastion without SSH, port-forwarding to RDS/ElastiCache | `docs/bastion-ssm.md` |

## 1. Three subnet tiers, at least two AZs

| Tier | Route to internet | Hosts |
|---|---|---|
| public | Internet Gateway | ALB/NLB (public), NAT Gateway |
| private | NAT or none (endpoints only) | ECS tasks, Lambda ENIs, internal NLB, bastion |
| database | none | RDS, ElastiCache, nothing else |

```hcl
locals {
  azs = slice(data.aws_availability_zones.available.names, 0, local.env.az_count)
  # /16 VPC -> /24 subnets: public 1-9, private 10-19, database 20-29
  public_cidrs   = [for i, _ in local.azs : cidrsubnet(local.env.vpc_cidr, 8, i + 1)]
  private_cidrs  = [for i, _ in local.azs : cidrsubnet(local.env.vpc_cidr, 8, i + 10)]
  database_cidrs = [for i, _ in local.azs : cidrsubnet(local.env.vpc_cidr, 8, i + 20)]
}

data "aws_availability_zones" "available" { state = "available" }
```

Derive subnet CIDRs with `cidrsubnet()` instead of hand-typed lists — one `vpc_cidr` per environment is the only input. Never hard-code AZ names (`us-east-1a`); account-specific AZ mappings differ.

**Non-overlapping CIDRs per environment** (`10.10.0.0/16` dev, `10.20.0.0/16` staging, `10.30.0.0/16` prod). Overlap blocks VPC peering, Transit Gateway, and VPN to a corporate network later — and renumbering a VPC means recreating it.

## 2. NAT Gateway vs endpoints

- A NAT Gateway costs a fixed hourly fee **per AZ** plus per-GB processing. One NAT per AZ is the HA answer for production; a single shared NAT is an acceptable cost trade-off for dev.
- Traffic to AWS APIs (ECR pulls, CloudWatch Logs, Secrets Manager) through NAT is billed per GB. Gateway endpoints for S3 and DynamoDB are **free** — always add them.
- If workloads only call AWS APIs, interface endpoints can replace NAT entirely. If they call third-party HTTPS APIs, you still need NAT (or an egress proxy).

See `docs/vpc-endpoints.md` for the endpoint matrix.

## 3. Security groups reference security groups

```hcl
resource "aws_security_group" "db" {
  name   = "orders-db-${local.name_suffix}"
  vpc_id = aws_vpc.this.id
}

resource "aws_vpc_security_group_ingress_rule" "db_from_api" {
  security_group_id            = aws_security_group.db.id
  referenced_security_group_id = module.orders_api_service.security_group_id
  from_port                    = 5432
  to_port                      = 5432
  ip_protocol                  = "tcp"
  description                  = "Postgres from orders API tasks"
}
```

- Allow by **source security group**, not by `vpc_cidr_block`. A CIDR rule admits every ENI in the VPC, including unrelated services and anything compromised.
- Prefer the standalone `aws_vpc_security_group_ingress_rule` / `egress_rule` resources over inline `ingress {}` blocks. Mixing inline blocks and standalone rules on the same group causes perpetual diffs.
- Every rule has a `description`. A common mistake is copying a rule and leaving a misleading description (e.g. "HTTPS" on port 22).
- Database-tier SGs have no egress requirement; drop the default allow-all egress where possible.

## 4. Bastion: SSM Session Manager, not SSH

Private subnet, no public IP, no key pair, no inbound rules, IMDSv2 required, `AmazonSSMManagedInstanceCore` attached. Full resource set and port-forward commands in `docs/bastion-ssm.md`.

Do not expose QA or debug hosts with a public IP and port 22 open to an office IP. Office IPs change, keys get shared, and the host drifts out of patching. If a team needs a shell, give it the SSM bastion; if it needs a test environment, give it an ECS service behind the same ALB/API Gateway pattern as production.

## 5. Private DNS for internal names

```hcl
resource "aws_route53_zone" "internal" {
  name = "${terraform.workspace}.internal"
  vpc { vpc_id = aws_vpc.this.id }
}

resource "aws_route53_record" "collector" {
  zone_id = aws_route53_zone.internal.zone_id
  name    = "otel"
  type    = "A"
  ttl     = 60
  records = [aws_instance.collector.private_ip]
}
```

- A private hosted zone needs only VPC association — no permissions on the public corporate zone, which CI roles often (rightly) lack.
- For ECS services prefer Cloud Map service discovery (`<service>.<namespace>`), which tracks task IPs automatically. Use a private zone for EC2 hosts and stable aliases.
- Enable `enable_dns_support` and `enable_dns_hostnames` on the VPC; interface endpoints with private DNS require both.

## 6. Outputs other stacks consume

Publish `vpc_id`, `private_subnet_ids`, `database_subnet_ids`, `vpc_endpoint_security_group_id`, and the bastion SG ID — as outputs and as SSM parameters (`/network/<env>/vpc-id`) so service stacks don't need `terraform_remote_state`. See `terraform-aws-foundations` → `docs/stack-layout.md`.

## Checklist

- [ ] One `/16` per environment, no overlap with other envs or on-prem ranges
- [ ] Subnets computed with `cidrsubnet`, AZs from the data source
- [ ] Database subnets have no route to the internet
- [ ] S3 and DynamoDB gateway endpoints present
- [ ] Interface endpoints sized to what private workloads actually call
- [ ] SG rules reference SGs, each with an accurate description
- [ ] Bastion via SSM: no public IP, no key pair, IMDSv2 required
- [ ] No public hosts with port 22 open
- [ ] VPC flow logs enabled at least in production
