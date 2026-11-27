---
name: aws-sns-sqs-fifo-pipeline
description: >
  Event ingestion pipeline on AWS: partner webhook → API Gateway → Lambda →
  SNS FIFO → several SQS FIFO consumers, plus S3 ObjectCreated fan-out. Covers
  per-entity ordering with MessageGroupId, correct deduplication ids, consumer
  idempotency, visibility timeouts, DLQs and redrive, partial batch responses,
  and replaying production events into a lower environment safely. Use when
  building or reviewing webhook receivers, SNS/SQS topology, or SQS-triggered Lambdas.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# SNS → SQS FIFO Event Pipeline

## Reference docs

| Topic | Read |
|---|---|
| MessageGroupId choice, dedup ids, 5-minute window, idempotent consumers | `docs/ordering-and-dedup.md` |
| Partial batch failures, DLQ, alarms, redrive, poison messages | `docs/failure-handling.md` |

## 1. Topology

```
partner webhook ─▶ API Gateway ─▶ receiver Lambda ─▶ SNS FIFO topic
                                                       ├─▶ SQS FIFO  ─▶ crm-sync Lambda
                                                       └─▶ SQS FIFO  ─▶ enrich Lambda ─▶ S3 (raw JSON)
S3 ObjectCreated ─▶ SNS (standard) ─┬─▶ SQS ─▶ load-to-db Lambda
                                    └─▶ SQS ─▶ erp-adapter Lambda
```

- The **receiver does almost nothing**: authenticate, validate shape, publish, return
  `202`. Partners retry on timeouts; a slow receiver multiplies duplicates.
- **SNS fan-out** lets each consumer fail, scale and redrive independently. Adding a
  consumer is a new subscription, not a code change in the producer.
- Each consumer queue has its **own DLQ**.

## 2. Receiver (Node 22)

```js
import { SNSClient, PublishCommand } from "@aws-sdk/client-sns";
import { verifySignature } from "./signature.js";

const sns = new SNSClient({});
const TOPIC_ARN = process.env.TOPIC_ARN;

export const handler = async (event) => {
  if (!verifySignature(event)) return { statusCode: 401, body: "" };

  let body;
  try { body = JSON.parse(event.body ?? ""); } catch { return { statusCode: 400, body: "invalid json" }; }

  const entityId = body?.data?.orderId;
  const eventId = body?.id;                         // provider's event id: stable across retries
  if (!entityId || !eventId) return { statusCode: 400, body: "missing orderId or id" };

  await sns.send(new PublishCommand({
    TopicArn: TOPIC_ARN,
    Message: JSON.stringify(body),
    MessageGroupId: String(entityId),               // order per entity, parallel across entities
    MessageDeduplicationId: String(eventId),
  }));
  return { statusCode: 202, body: JSON.stringify({ accepted: true }) };
};
```

Common mistakes:

- **No signature verification.** Validate the HMAC/signature header with a
  constant-time compare against a secret from SSM/Secrets Manager.
- **Dedup id from `requestContext.requestId`.** Every partner retry is a new request
  with a new id, so SNS never deduplicates it. Use the provider's event id or a hash
  of the canonical payload.
- **Returning a fake sample event** when the body is empty "for local testing". Keep
  fixtures in `events/*.json`, never in the production code path.
- **Logging the full payload** at INFO. Partner payloads often carry PII; log ids.

## 3. Template essentials

```yaml
EventsTopic:
  Type: AWS::SNS::Topic
  Properties:
    TopicName: !Sub orders-events-${Environment}.fifo
    FifoTopic: true
    ContentBasedDeduplication: false
    KmsMasterKeyId: alias/aws/sns

CrmSyncQueue:
  Type: AWS::SQS::Queue
  Properties:
    QueueName: !Sub orders-crm-sync-${Environment}.fifo
    FifoQueue: true
    VisibilityTimeout: 360                 # >= 6x the consumer's 60s timeout
    SqsManagedSseEnabled: true
    RedrivePolicy:
      deadLetterTargetArn: !GetAtt CrmSyncDlq.Arn
      maxReceiveCount: 5
CrmSyncDlq:
  Type: AWS::SQS::Queue
  Properties:
    QueueName: !Sub orders-crm-sync-dlq-${Environment}.fifo
    FifoQueue: true
    MessageRetentionPeriod: 1209600       # 14 days, the maximum

CrmSyncSubscription:
  Type: AWS::SNS::Subscription
  Properties:
    Protocol: sqs
    TopicArn: !Ref EventsTopic
    Endpoint: !GetAtt CrmSyncQueue.Arn
    RawMessageDelivery: true               # consumer gets the payload, not the SNS envelope

CrmSyncQueuePolicy:
  Type: AWS::SQS::QueuePolicy
  Properties:
    Queues: [!Ref CrmSyncQueue]
    PolicyDocument:
      Version: "2012-10-17"
      Statement:
        - Effect: Allow
          Principal: { Service: sns.amazonaws.com }
          Action: sqs:SendMessage
          Resource: !GetAtt CrmSyncQueue.Arn
          Condition: { ArnEquals: { aws:SourceArn: !Ref EventsTopic } }
```

If the SNS topic uses a customer-managed KMS key, the queue's key policy must let
`sns.amazonaws.com` use it. `alias/aws/sns` cannot be used for cross-account delivery.

## 4. Consumer settings

| Setting | Guidance |
|---|---|
| `VisibilityTimeout` | ≥ 6 × function timeout (AWS guidance for Lambda pollers) |
| `maxReceiveCount` | 3–5. A value like 1000 keeps a poison message cycling for days |
| `BatchSize` | 1–10 for FIFO; larger batches amplify head-of-line blocking |
| `FunctionResponseTypes` | Always `[ReportBatchItemFailures]` |
| `ScalingConfig.MaximumConcurrency` | Cap to protect databases and partner rate limits |
| Function timeout | Lower than visibility timeout, with headroom for retries inside the call |

## 5. S3 → SNS → SQS

When raw delivery is off (S3 notifications through standard SNS), the SQS body is an
SNS envelope whose `Message` field is the S3 event as a **string**:

```python
def s3_records(sqs_body: str) -> list[dict]:
    payload = json.loads(sqs_body)
    if payload.get("Type") == "Notification":
        payload = json.loads(payload["Message"])
    if payload.get("Event") == "s3:TestEvent":
        return []
    return payload.get("Records", [])
```

Object keys in S3 events are URL-encoded: `urllib.parse.unquote_plus(key)`.

## 6. Replaying production events into a lower environment

Subscribing a development queue to the production topic (cross-account topic
policy + queue policy with the prod topic as `aws:SourceArn`) is a powerful way to
test with real traffic, but it copies **production personal data** into a less
protected account. Prefer, in order:

1. Synthetic events generated from the schema.
2. A masking Lambda in production that publishes a redacted copy to a replay topic.
3. Direct subscription only with explicit data-protection sign-off, encryption,
   short retention, and the dev consumer unable to call partner APIs or send email.

## Checklist

- [ ] Receiver verifies signature, validates, publishes, returns 202 quickly
- [ ] `MessageGroupId` = business entity id; dedup id = provider event id or hash
- [ ] Consumers idempotent beyond the 5-minute dedup window
- [ ] Every queue has a FIFO/standard-matching DLQ, 14-day retention, depth alarm
- [ ] Visibility timeout ≥ 6× function timeout; `maxReceiveCount` 3–5
- [ ] SQS-triggered functions use `ReportBatchItemFailures` and raise on failure
- [ ] Queue policies restrict `aws:SourceArn`; topics and queues encrypted
- [ ] No production PII replayed into lower environments without masking
