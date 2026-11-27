# SES Transactional Email

## Domain identity with Easy DKIM

```hcl
resource "aws_sesv2_email_identity" "domain" {
  email_identity         = var.mail_domain              # e.g. example.com
  configuration_set_name = aws_sesv2_configuration_set.app.configuration_set_name
}

resource "aws_route53_record" "dkim" {
  provider = aws.dns                                     # zone may live in a DNS account
  count    = 3                                           # Easy DKIM always issues 3 tokens
  zone_id  = var.mail_zone_id
  name     = "${aws_sesv2_email_identity.domain.dkim_signing_attributes[0].tokens[count.index]}._domainkey"
  type     = "CNAME"
  ttl      = 600
  records  = ["${aws_sesv2_email_identity.domain.dkim_signing_attributes[0].tokens[count.index]}.dkim.amazonses.com"]
}
```

`count = 3` is correct here because the number of tokens is fixed and known before
apply; `for_each` over the token list would fail because the values are unknown at plan.

The legacy `aws_ses_domain_identity` + `aws_ses_domain_dkim` pair also works; prefer the
SESv2 resources for new code — they combine identity, DKIM and configuration set.

## Cross-account DNS

When the hosted zone belongs to a central DNS account, declare a provider alias that
assumes a role there and use it only for `aws_route53_record`:

```hcl
provider "aws" {
  alias  = "dns"
  region = var.aws_region
  assume_role { role_arn = var.dns_account_role_arn }
}
```

Keep the role restricted to `route53:ChangeResourceRecordSets` / `GetChange` /
`ListResourceRecordSets` on the specific zone. Document the alias in the stack README;
an undeclared alias fails `terraform init` with a confusing error.

## Custom MAIL FROM, SPF and DMARC

DKIM alone is not enough for modern inbox providers. Align the envelope sender with your
domain and publish policies:

```hcl
resource "aws_sesv2_email_identity_mail_from_attributes" "domain" {
  email_identity         = aws_sesv2_email_identity.domain.email_identity
  mail_from_domain       = "mail.${var.mail_domain}"
  behavior_on_mx_failure = "USE_DEFAULT_VALUE"
}

resource "aws_route53_record" "mail_from_mx" {
  provider = aws.dns
  zone_id  = var.mail_zone_id
  name     = "mail.${var.mail_domain}"
  type     = "MX"
  ttl      = 600
  records  = ["10 feedback-smtp.${var.aws_region}.amazonses.com"]
}

resource "aws_route53_record" "mail_from_spf" {
  provider = aws.dns
  zone_id  = var.mail_zone_id
  name     = "mail.${var.mail_domain}"
  type     = "TXT"
  ttl      = 600
  records  = ["v=spf1 include:amazonses.com ~all"]
}

resource "aws_route53_record" "dmarc" {
  provider = aws.dns
  zone_id  = var.mail_zone_id
  name     = "_dmarc.${var.mail_domain}"
  type     = "TXT"
  ttl      = 600
  records  = ["v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@${var.mail_domain}"]
}
```

Start DMARC at `p=none` while monitoring reports, then move to `quarantine` / `reject`.
If the apex already has a DMARC record managed elsewhere, do not create a second one.

## Configuration set and bounce handling

```hcl
resource "aws_sesv2_configuration_set" "app" {
  configuration_set_name = "app-${terraform.workspace}"
  reputation_options { reputation_metrics_enabled = true }
  suppression_options { suppressed_reasons = ["BOUNCE", "COMPLAINT"] }
}

resource "aws_sesv2_configuration_set_event_destination" "feedback" {
  configuration_set_name = aws_sesv2_configuration_set.app.configuration_set_name
  event_destination_name = "bounces-complaints"
  event_destination {
    enabled              = true
    matching_event_types = ["BOUNCE", "COMPLAINT", "REJECT"]
    sns_destination { topic_arn = aws_sns_topic.email_feedback.arn }
  }
}
```

Unhandled bounces and complaints get an account's sending paused. Route them to a topic
or queue, and stop emailing addresses that hard-bounce.

## Sandbox vs production

New SES accounts are in the **sandbox**: you can send only to verified identities, with
low quotas. Production access is requested per region through AWS Support.

```hcl
resource "aws_sesv2_email_identity" "sandbox_recipient" {
  for_each       = local.is_prod ? toset([]) : toset(var.sandbox_test_recipients)
  email_identity = each.value
}
```

- Verified test recipients exist only in non-prod and come from a variable, never from
  addresses hard-coded in `.tf` files.
- Each recipient receives a verification email; the identity stays pending until clicked.

## Sending from applications

- Grant the task role `ses:SendEmail` / `ses:SendRawEmail` on the domain identity ARN and
  the configuration set ARN, with a `ses:FromAddress` condition if useful.
- Use the SES API with the task role, not SMTP credentials. SMTP users are long-lived IAM
  access keys; app passwords of third-party mailboxes in environment variables are worse.
- Implement retries with exponential backoff and jitter for `Throttling` errors; SES
  rate limits are per second.

## Checklist

- [ ] Domain identity verified; 3 DKIM CNAMEs published
- [ ] Custom MAIL FROM with MX + SPF; DMARC record present
- [ ] Configuration set with suppression list and bounce/complaint destination
- [ ] Sandbox recipients only outside prod, from variables
- [ ] Production access requested for the region before go-live
- [ ] Apps send via API with role credentials, not SMTP passwords
