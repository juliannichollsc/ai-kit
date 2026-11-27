# Failure Handling for SQS-Triggered Lambdas

## The silent-loss trap

For an SQS event source, Lambda deletes the whole batch when the function
**returns** — whatever it returns. A common mistake is copying an API-style handler:

```python
except Exception as e:
    return {"statusCode": 500, "body": str(e)}   # batch considered SUCCESS → messages deleted
```

The messages are gone, no retry, no DLQ. Signal failure by **raising**, or — better —
by returning a partial batch response.

## Partial batch responses

Enable on the event source:

```yaml
Events:
  Queue:
    Type: SQS
    Properties:
      Queue: !GetAtt OrdersQueue.Arn
      BatchSize: 10
      FunctionResponseTypes: [ReportBatchItemFailures]
```

### Standard queue (Python)

```python
def lambda_handler(event, context):
    failures = []
    for record in event["Records"]:
        try:
            process(record)
        except Exception:
            logger.exception("record failed", extra={"message_id": record["messageId"]})
            failures.append({"itemIdentifier": record["messageId"]})
    return {"batchItemFailures": failures}
```

### FIFO queue: stop at the first failure

Once a message fails, every **later** message in the batch must also be reported
as failed, or they would be deleted ahead of the failed one and break ordering.

```python
def lambda_handler(event, context):
    records = event["Records"]
    for i, record in enumerate(records):
        try:
            process(record)
        except Exception:
            logger.exception("record failed; returning rest of batch",
                             extra={"message_id": record["messageId"]})
            return {"batchItemFailures": [{"itemIdentifier": r["messageId"]} for r in records[i:]]}
    return {"batchItemFailures": []}
```

### Node 22

```js
export const handler = async (event) => {
  const failures = [];
  for (const [i, record] of event.Records.entries()) {
    try {
      await processRecord(record);
    } catch (err) {
      console.error(JSON.stringify({ msg: "record failed", messageId: record.messageId, err: err.message }));
      // FIFO: fail this and all remaining records
      failures.push(...event.Records.slice(i).map((r) => ({ itemIdentifier: r.messageId })));
      break;
    }
  }
  return { batchItemFailures: failures };
};
```

An unexpected exception that escapes the handler still fails the whole batch —
acceptable as a last resort.

## Transactions per message

When a consumer writes to a database, give each message its own transaction (or
a savepoint inside a batch transaction) so one bad record does not roll back the
others:

```python
for record in records:
    savepoint = session.begin_nested()
    try:
        handle(session, record)
        savepoint.commit()
    except Exception:
        savepoint.rollback()
        failures.append({"itemIdentifier": record["messageId"]})
session.commit()
```

Commit **before** returning: if the function times out after processing but before
commit, the messages reappear and idempotency must absorb the replay.

## Retryable vs non-retryable errors

| Error | Action |
|---|---|
| Partner 5xx, timeout, throttling, DB connection loss | Report as failure → SQS retries after visibility timeout |
| Malformed payload, schema violation | Do not retry. Log, store in a "rejected" table or S3, report success |
| Business rule cannot be satisfied yet (missing reference data) | Persist to a manual-review table with a reason; report success; a scheduled job retries once resolved |

Retrying a permanently bad message only delays its arrival in the DLQ and blocks
its FIFO group meanwhile.

## DLQ, alarm and redrive

```yaml
OrdersDlqAlarm:
  Type: AWS::CloudWatch::Alarm
  Properties:
    AlarmName: !Sub orders-dlq-not-empty-${Environment}
    Namespace: AWS/SQS
    MetricName: ApproximateNumberOfMessagesVisible
    Dimensions: [{ Name: QueueName, Value: !GetAtt OrdersDlq.QueueName }]
    Statistic: Maximum
    Period: 300
    EvaluationPeriods: 1
    Threshold: 0
    ComparisonOperator: GreaterThanThreshold
    TreatMissingData: notBreaching
    AlarmActions: [!Ref AlertsTopic]
```

Also alarm on `ApproximateAgeOfOldestMessage` of the main queue — a growing age
means consumers are stuck even if nothing reaches the DLQ yet.

Redrive after fixing the cause (works for standard and FIFO queues):

```bash
aws sqs start-message-move-task \
  --source-arn arn:aws:sqs:us-east-1:123456789012:orders-crm-sync-dlq-production.fifo \
  --destination-arn arn:aws:sqs:us-east-1:123456789012:orders-crm-sync-production.fifo
```

Before redriving: confirm the fix is deployed, sample a few messages, and make
sure consumers are idempotent — redrive is a bulk replay.

## Observability per message

Log one structured line per record with `messageId`, `MessageGroupId`, the business
id, outcome and duration, plus a batch summary (`processed`, `failed`, `skipped`).
Correlate with the receiver by propagating the provider event id as a message
attribute.
