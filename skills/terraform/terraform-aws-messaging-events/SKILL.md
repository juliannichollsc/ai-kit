---
name: terraform-aws-messaging-events
description: >
  Asynchronous messaging on AWS with Terraform: EventBridge custom buses with
  map-driven routing rules to SQS, SQS queues with dead-letter queues and alarms,
  S3 event notifications, SNS topics with scoped policies and KMS, and SES email
  sending with DKIM/SPF/DMARC. Use when adding queues, event routing, topics,
  S3 triggers or transactional email, or when reviewing resource policies on them.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Messaging and Events — EventBridge, SQS, SNS, SES

Builds on `terraform-aws-foundations`. Consumers usually run as ECS workers
(`terraform-aws-ecs-fargate-service`); producers publish with their task role.

## Reference docs

| Topic | Read |
|---|---|
| Event bus → rules → SQS fan-out, S3 → SQS, DLQ alarms | `docs/eventbridge-sqs-fanout.md` |
| SES domain identity, DKIM, MAIL FROM, SPF/DMARC, sandbox | `docs/ses-email.md` |

## 1. Choosing the primitive

| Need | Use |
|---|---|
| One producer, one consumer, buffering, retries | SQS queue + DLQ |
| Route domain events by type to several consumers | EventBridge custom bus → rules → SQS |
| Push to many subscribers (HTTP, SMS, mobile push, email) | SNS topic |
| React to object uploads | S3 notification → SQS (or EventBridge) |
| Transactional email | SES |

Put a queue in front of every consumer service, even when routing through EventBridge
or SNS. The queue gives retries, back-pressure and a DLQ; direct targets do not.

## 2. SQS queue with DLQ

```hcl
resource "aws_sqs_queue" "orders_dlq" {
  name                      = "orders-events-dlq-${terraform.workspace}"
  message_retention_seconds = 1209600            # 14 days, the maximum
  sqs_managed_sse_enabled   = true
}

resource "aws_sqs_queue" "orders" {
  name                       = "orders-events-${terraform.workspace}"
  visibility_timeout_seconds = 180               # >= 6x consumer processing time
  receive_wait_time_seconds  = 20                # long polling
  message_retention_seconds  = 345600            # 4 days
  sqs_managed_sse_enabled    = true

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.orders_dlq.arn
    maxReceiveCount     = 5
  })
}

resource "aws_sqs_queue_redrive_allow_policy" "orders_dlq" {
  queue_url = aws_sqs_queue.orders_dlq.id
  redrive_allow_policy = jsonencode({
    redrivePermission = "byQueue"
    sourceQueueArns   = [aws_sqs_queue.orders.arn]
  })
}
```

- **Visibility timeout** shorter than processing time causes duplicate processing: the
  message reappears while the first consumer is still working. AWS recommends at least
  6× the expected processing time when used with Lambda; apply the same margin to
  workers.
- **maxReceiveCount** between 3 and 10. Too high (e.g. 10 with a 10 s timeout) keeps a
  poison message cycling for minutes before it reaches the DLQ.
- **Long polling** (`receive_wait_time_seconds = 20`) cuts empty receives and cost.
- DLQ retention must be **longer** than the source queue's, or messages expire before
  anyone looks at them.
- Consumers must be idempotent: SQS standard queues deliver at least once.

## 3. Resource policies: always scope by source

Every service-principal statement on a queue or topic needs a condition binding it to
the exact source resource and account.

```hcl
data "aws_iam_policy_document" "orders_queue" {
  statement {
    sid       = "AllowEventBridgeRule"
    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.orders.arn]
    principals {
      type        = "Service"
      identifiers = ["events.amazonaws.com"]
    }
    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_cloudwatch_event_rule.orders.arn]
    }
  }
}
```

Anti-pattern: `Principal = { AWS = "*" }` with broad actions (`SNS:*`-style lists
including `DeleteTopic`, `AddPermission`). Even with a `SourceOwner` condition, grant only
the actions the publisher needs (`sns:Publish`, `sqs:SendMessage`).

## 4. SNS topic

```hcl
resource "aws_sns_topic" "alerts" {
  name              = "orders-alerts-${terraform.workspace}"
  kms_master_key_id = aws_kms_key.messaging.arn
}

resource "aws_sns_topic_subscription" "alerts_sms" {
  for_each  = toset(var.alert_sms_numbers)   # supplied per environment, never literals
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "sms"
  endpoint  = each.value
}
```

- The AWS-managed key `alias/aws/sns` cannot be used when **AWS services** (CloudWatch
  alarms, EventBridge, S3) publish to the topic: its key policy does not trust them. Use
  a customer-managed KMS key whose policy allows those service principals
  `kms:GenerateDataKey*` and `kms:Decrypt`.
- Phone numbers and email addresses are personal data. Pass them through variables
  sourced from CI secrets or a private tfvars, not committed defaults.
- For OTP/SMS delivery to end users, publish directly to the phone number
  (`Publish` with `PhoneNumber`) from the app; topic subscriptions are for fixed
  operator lists.

## 5. Alarms on the DLQ

A DLQ without an alarm is a silent data loss sink.

```hcl
resource "aws_cloudwatch_metric_alarm" "orders_dlq" {
  alarm_name          = "orders-dlq-not-empty-${terraform.workspace}"
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateNumberOfMessagesVisible"
  dimensions          = { QueueName = aws_sqs_queue.orders_dlq.name }
  statistic           = "Maximum"
  period              = 300
  evaluation_periods  = 1
  threshold           = 0
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

Also alarm on `ApproximateAgeOfOldestMessage` of the main queue to detect stuck consumers.

## 6. Wiring consumers

Publish queue URLs and the bus name to consumers as environment variables or SSM
parameters, and grant the task role only `sqs:ReceiveMessage`, `sqs:DeleteMessage`,
`sqs:ChangeMessageVisibility`, `sqs:GetQueueAttributes` on its own queue, and
`events:PutEvents` on the bus for producers.

## Checklist

- [ ] Every consumer has its own queue with a DLQ and redrive allow policy
- [ ] Visibility timeout ≥ 6× processing time; long polling on
- [ ] DLQ retention > source retention; alarm on DLQ depth and oldest message age
- [ ] Queue/topic policies scoped with `aws:SourceArn` / `aws:SourceAccount`
- [ ] SNS encrypted with a customer-managed key when AWS services publish
- [ ] No phone numbers or emails hard-coded in `.tf` files
- [ ] SES: DKIM, custom MAIL FROM, SPF, DMARC; sandbox identities only in non-prod
