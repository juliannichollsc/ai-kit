# SSM Session Manager Bastion

A bastion that has no public IP, no SSH key, and no inbound rules. Access is
authenticated by IAM and logged by CloudTrail; nothing is listening on the internet.

## Resources

```hcl
data "aws_ssm_parameter" "al2023_ami" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

resource "aws_iam_role" "bastion" {
  name = "bastion-${local.name_suffix}"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "bastion_ssm" {
  role       = aws_iam_role.bastion.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "bastion" {
  name = "bastion-${local.name_suffix}"
  role = aws_iam_role.bastion.name
}

resource "aws_security_group" "bastion" {
  name        = "bastion-${local.name_suffix}"
  description = "SSM bastion - no inbound rules"
  vpc_id      = aws_vpc.this.id
}

resource "aws_vpc_security_group_egress_rule" "bastion_https" {
  security_group_id = aws_security_group.bastion.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
  description       = "SSM agent to SSM endpoints"
}

resource "aws_instance" "bastion" {
  ami                         = data.aws_ssm_parameter.al2023_ami.value
  instance_type               = "t3.micro"
  subnet_id                   = aws_subnet.private[0].id
  associate_public_ip_address = false
  iam_instance_profile        = aws_iam_instance_profile.bastion.name
  vpc_security_group_ids      = [aws_security_group.bastion.id]

  metadata_options {
    http_tokens                 = "required" # IMDSv2 only
    http_put_response_hop_limit = 1
  }

  root_block_device {
    encrypted   = true
    volume_type = "gp3"
  }

  # A new AMI is published regularly; don't replace the bastion on every plan.
  # Upgrade deliberately: terraform apply -replace=aws_instance.bastion
  lifecycle {
    ignore_changes = [ami]
  }

  tags = { Name = "bastion-${local.name_suffix}" }
}
```

Then allow the bastion SG as a **source** on the database/cache SGs, on their port only.

### Design notes

- **No key pair.** A generated `tls_private_key` stored in SSM is still a shared long-lived credential; Session Manager makes it unnecessary.
- **Private subnet** with NAT, or with interface endpoints `ssm`, `ssmmessages`, `ec2messages` if there is no NAT.
- The AMI comes from the public SSM parameter, so no hard-coded AMI IDs per region.
- `ignore_changes = [ami]` + `-replace` gives controlled upgrades instead of surprise replacements.
- Enable Session Manager logging (S3 or CloudWatch) in production via the account-level `SSM-SessionManagerRunShell` document preferences.

## Using it

Prerequisites on the operator machine: AWS CLI v2 and the Session Manager plugin.

```bash
# Interactive shell
aws ssm start-session --target "$BASTION_ID"

# Port-forward local 15432 to a private RDS endpoint through the bastion
aws ssm start-session \
  --target "$BASTION_ID" \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters "host=$DB_HOST,portNumber=5432,localPortNumber=15432"

psql "host=localhost port=15432 dbname=app user=app_admin"
```

Look up IDs instead of copying them:

```bash
BASTION_ID=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=bastion-staging" "Name=instance-state-name,Values=running" \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

DB_HOST=$(aws ssm get-parameter --name /orders/staging/db-host \
  --with-decryption --query Parameter.Value --output text)
```

The same command works for ElastiCache (`portNumber=6379`) or an internal ALB (`443`).

## IAM for operators

Grant humans `ssm:StartSession` scoped to the bastion by tag, plus `ssm:TerminateSession` on their own sessions:

```hcl
data "aws_iam_policy_document" "bastion_access" {
  statement {
    actions   = ["ssm:StartSession"]
    resources = ["arn:aws:ec2:${var.aws_region}:${local.env.account_id}:instance/*"]
    condition {
      test     = "StringEquals"
      variable = "ssm:resourceTag/Name"
      values   = ["bastion-${local.name_suffix}"]
    }
  }
  statement {
    actions = ["ssm:StartSession"]
    resources = [
      "arn:aws:ssm:${var.aws_region}::document/AWS-StartPortForwardingSessionToRemoteHost",
      "arn:aws:ssm:${var.aws_region}:${local.env.account_id}:document/SSM-SessionManagerRunShell",
    ]
  }
  statement {
    actions   = ["ssm:TerminateSession", "ssm:ResumeSession"]
    resources = ["arn:aws:ssm:*:*:session/$${aws:userid}-*"]
  }
}
```

(`$${...}` escapes Terraform interpolation so IAM receives the literal `${aws:userid}` policy variable.)
