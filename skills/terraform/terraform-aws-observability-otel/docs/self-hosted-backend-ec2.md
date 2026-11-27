# Self-Hosted Observability Backend on EC2

A single EC2 instance running an open-source backend (ClickHouse-based stacks, Grafana LGTM,
etc.) via Docker Compose is a reasonable **dev/PoC** choice: cheap, full control, no per-GB
ingestion bill. For production, prefer a managed backend or a properly clustered deployment.

## Layout

```
VPC private subnet ── EC2 (docker compose)  ◄── OTLP 4317/4318 from collector SG only
                         │  data on dedicated encrypted EBS (/var/lib/observability)
                         ▼
public subnets ─── ALB :443 (TLS 1.3 policy) ──► EC2 UI port   (+ :80 → 301 to :443)
private hosted zone  <env>.internal  ── A record otel-backend → instance private IP
```

## Instance

```hcl
data "aws_ssm_parameter" "al2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

resource "aws_instance" "otel_backend" {
  count                       = local.env.enable_selfhosted_otel ? 1 : 0
  ami                         = data.aws_ssm_parameter.al2023.value
  instance_type               = "t3.xlarge"         # ClickHouse-based stacks want >= 16 GB RAM
  subnet_id                   = var.private_subnet_ids[0]
  associate_public_ip_address = false
  vpc_security_group_ids      = [aws_security_group.otel_backend[0].id]
  iam_instance_profile        = aws_iam_instance_profile.ssm_only.name   # Session Manager, no SSH
  user_data                   = templatefile("${path.module}/otel/backend-bootstrap.sh.tftpl", {
    external_url = "https://observability.${local.base_domain}"
  })
  user_data_replace_on_change = true

  metadata_options { http_tokens = "required" }      # IMDSv2 only
  root_block_device {
    volume_size = 30
    volume_type = "gp3"
    encrypted   = true
  }
  lifecycle { ignore_changes = [ami] }               # replace on purpose: apply -replace=...
}

resource "aws_ebs_volume" "otel_data" {               # survives instance replacement
  count             = local.env.enable_selfhosted_otel ? 1 : 0
  availability_zone = aws_instance.otel_backend[0].availability_zone
  size              = 100
  type              = "gp3"
  encrypted         = true
}

resource "aws_volume_attachment" "otel_data" {
  count       = local.env.enable_selfhosted_otel ? 1 : 0
  device_name = "/dev/sdf"
  volume_id   = aws_ebs_volume.otel_data[0].id
  instance_id = aws_instance.otel_backend[0].id
}
```

A separate `aws_ebs_volume` (instead of an inline `ebs_block_device` with
`delete_on_termination = true`) keeps the data when the instance is replaced. Add a DLM
snapshot policy if the data matters.

## Bootstrap script rules (`backend-bootstrap.sh.tftpl`)

```bash
#!/bin/bash
set -euxo pipefail
exec > >(tee /var/log/backend-bootstrap.log) 2>&1

dnf install -y docker xfsprogs && systemctl enable --now docker
# install the compose plugin at a pinned version (not "latest")

# 1. Wait for the data volume; Nitro instances expose /dev/sdf as /dev/nvme1n1
for _ in $(seq 1 60); do
  for d in /dev/nvme1n1 /dev/xvdf; do [ -b "$d" ] && DATA_DEV="$d" && break 2; done
  sleep 2
done
[ -n "$${DATA_DEV:-}" ] || { echo "data volume not found"; exit 1; }

# 2. Format only if empty — idempotent across reboots and re-runs
blkid "$DATA_DEV" >/dev/null || mkfs.xfs "$DATA_DEV"
mkdir -p /var/lib/observability
UUID=$(blkid -s UUID -o value "$DATA_DEV")
grep -q "$UUID" /etc/fstab || echo "UUID=$UUID /var/lib/observability xfs defaults,nofail 0 2" >> /etc/fstab
mount -a

# 3. Compose files pinned to a release tag; bind-mount data under /var/lib/observability
# 4. docker compose up -d, then wait for health
for i in $(seq 1 60); do
  curl -sf http://localhost:8080/api/health && exit 0
  sleep 10
done
echo "backend health timeout"; exit 1
```

Notes:
- In a `.tftpl`, shell `${VAR}` must be written `$${VAR}`; plain `$VAR` needs no escaping.
  Prefer plain `$VAR` and keep `${...}` for Terraform variables only.
- Mount by **UUID** in fstab, not device name — NVMe names can change between boots.
- Clone or download the backend's compose files **at a pinned tag**, never the default branch.
- Set `restart: unless-stopped` on long-running containers; leave one-shot migration
  containers on their default so they do not loop.
- Configure retention explicitly (e.g. traces/logs 7–15 days, metrics 30 days) and size EBS for it.

## Exposure and auth

- OTLP ports: ingress **only from the collector's security group**.
- UI: ALB in public subnets, HTTPS listener with `ssl_policy = "ELBSecurityPolicy-TLS13-1-2-2021-06"`
  and an ACM certificate in the same region; HTTP listener does a `redirect` to 443 with `HTTP_301`.
  The instance SG allows the UI port only from the ALB SG.
- Many self-hosted UIs ship with weak or no auth in community editions. **Never expose the UI
  to the internet without an auth layer**: ALB `authenticate-oidc` / `authenticate-cognito`
  action, a VPN, or an SG restricted to known CIDRs.
- Set the backend's "external URL" setting to the public HTTPS URL, otherwise the SPA behind
  the ALB loads blank or redirects to the private address.

## DNS

```hcl
resource "aws_route53_zone" "internal" {
  name = "${terraform.workspace}.internal"
  vpc { vpc_id = var.vpc_id }
}

resource "aws_route53_record" "otel_backend" {
  zone_id = aws_route53_zone.internal.zone_id
  name    = "otel-backend"
  type    = "A"
  ttl     = 60
  records = [aws_instance.otel_backend[0].private_ip]
}
```

A private zone avoids needing write permissions on the corporate public zone from CI. Create
the public alias for the ALB only when the deploy role is allowed to, behind a boolean variable.
