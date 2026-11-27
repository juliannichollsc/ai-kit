# EventBridge → SQS Fan-out and S3 Notifications

## Custom bus with map-driven routing

Define consumers once in a map; generate queues, rules, targets and policies with
`for_each`. Adding a consumer becomes a one-line change and every consumer gets the
same hardening.

```hcl
resource "aws_cloudwatch_event_bus" "domain" {
  name = "orders-bus-${terraform.workspace}"
}

locals {
  consumers = {
    notifications = { detail_types = ["order.created", "order.cancelled"] }
    billing       = { detail_types = ["order.created"] }
    fulfilment    = { detail_types = ["order.paid"] }
  }
}

resource "aws_sqs_queue" "consumer_dlq" {
  for_each                  = local.consumers
  name                      = "${each.key}-dlq-${terraform.workspace}"
  message_retention_seconds = 1209600
  sqs_managed_sse_enabled   = true
}

resource "aws_sqs_queue" "consumer" {
  for_each                   = local.consumers
  name                       = "${each.key}-queue-${terraform.workspace}"
  visibility_timeout_seconds = 180
  receive_wait_time_seconds  = 20
  sqs_managed_sse_enabled    = true
  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.consumer_dlq[each.key].arn
    maxReceiveCount     = 5
  })
}

resource "aws_cloudwatch_event_rule" "consumer" {
  for_each       = local.consumers
  name           = "${each.key}-rule-${terraform.workspace}"
  event_bus_name = aws_cloudwatch_event_bus.domain.name
  event_pattern = jsonencode({
    source        = ["acme.orders"]
    "detail-type" = each.value.detail_types
  })
}

resource "aws_cloudwatch_event_target" "consumer" {
  for_each       = local.consumers
  rule           = aws_cloudwatch_event_rule.consumer[each.key].name
  event_bus_name = aws_cloudwatch_event_bus.domain.name
  arn            = aws_sqs_queue.consumer[each.key].arn

  retry_policy {
    maximum_event_age_in_seconds = 3600
    maximum_retry_attempts       = 10
  }
  dead_letter_config {
    arn = aws_sqs_queue.consumer_dlq[each.key].arn   # delivery failures, not processing failures
  }
}

data "aws_iam_policy_document" "consumer_queue" {
  for_each = local.consumers
  statement {
    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.consumer[each.key].arn, aws_sqs_queue.consumer_dlq[each.key].arn]
    principals {
      type        = "Service"
      identifiers = ["events.amazonaws.com"]
    }
    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_cloudwatch_event_rule.consumer[each.key].arn]
    }
  }
}

resource "aws_sqs_queue_policy" "consumer" {
  for_each  = local.consumers
  queue_url = aws_sqs_queue.consumer[each.key].id
  policy    = data.aws_iam_policy_document.consumer_queue[each.key].json
}
```

Design notes:

- **Match on `source` and `detail-type`**, not only one. A rule matching only
  `detail-type = "notification"` also catches any other producer that reuses the name.
- Name detail-types as past-tense domain facts (`order.created`), not as destination
  names (`notification`). Routing to destinations is the rule's job; producers should not
  know who consumes.
- One event can match several rules — that is the fan-out. Do not have the producer
  publish the same payload once per consumer.
- The target `dead_letter_config` catches events EventBridge could not **deliver** (for
  example, a queue policy mistake). Processing failures go to the queue's own DLQ.
- Enable an archive on the bus (`aws_cloudwatch_event_archive`) in production to replay
  events after a consumer bug.

## Producer permissions

```hcl
data "aws_iam_policy_document" "publish_orders" {
  statement {
    actions   = ["events:PutEvents"]
    resources = [aws_cloudwatch_event_bus.domain.arn]
  }
}
```

Pass the bus name to producers as `EVENT_BUS_NAME`.

## S3 → SQS notifications

```hcl
data "aws_iam_policy_document" "uploads_queue" {
  statement {
    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.uploads.arn]
    principals {
      type        = "Service"
      identifiers = ["s3.amazonaws.com"]
    }
    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_s3_bucket.uploads.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "aws:SourceAccount"
      values   = [data.aws_caller_identity.current.account_id]
    }
  }
}

resource "aws_sqs_queue_policy" "uploads" {
  queue_url = aws_sqs_queue.uploads.id
  policy    = data.aws_iam_policy_document.uploads_queue.json
}

resource "aws_s3_bucket_notification" "uploads" {
  bucket = aws_s3_bucket.uploads.id
  queue {
    queue_arn     = aws_sqs_queue.uploads.arn
    events        = ["s3:ObjectCreated:*"]
    filter_prefix = "incoming/"
  }
  depends_on = [aws_sqs_queue_policy.uploads]   # S3 validates the destination on create
}
```

- Bucket names are global: an `ArnLike` wildcard such as `arn:aws:s3:::prefix-*` admits
  buckets in **other accounts** with that prefix. Use exact ARNs plus `aws:SourceAccount`.
- A bucket has a single notification configuration. Managing it from two stacks makes
  them overwrite each other; when several consumers need the same events, enable
  `eventbridge = true` on the notification and route with rules instead.
- If the queue uses a customer-managed KMS key, its key policy must allow
  `s3.amazonaws.com` to `kms:GenerateDataKey` and `kms:Decrypt`.

## Testing a route

```bash
aws events put-events --entries '[{
  "EventBusName":"orders-bus-staging",
  "Source":"acme.orders",
  "DetailType":"order.created",
  "Detail":"{\"orderId\":\"test-1\"}"
}]'
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 10
```

If the event is accepted but never arrives, check the rule's `FailedInvocations` metric
and the target DLQ — almost always a missing or mis-scoped queue policy.
