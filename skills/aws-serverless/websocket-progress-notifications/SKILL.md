---
name: websocket-progress-notifications
description: >
  Push progress and results of long-running asynchronous jobs (document OCR,
  report generation, bulk imports) to browsers with API Gateway WebSocket APIs,
  Lambda and DynamoDB. Covers route design, connection registry with TTL,
  authorization on $connect, subscribing a connection to a job, pushing with
  post_to_connection, stale connection cleanup, scoped IAM, and when polling or
  SSE is the better choice. Use when a UI must wait for a backend job that takes
  longer than an HTTP request should.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# WebSocket Progress Notifications

## Reference docs

| Topic | Read |
|---|---|
| Full SAM template: API, routes, authorizer, table, roles, permissions | `docs/sam-websocket-template.md` |

## 1. Do you need WebSockets?

| Option | Choose when |
|---|---|
| **Polling** `GET /jobs/{id}` every 2–5 s | Jobs take < 1 min, few concurrent users. Simplest, stateless, cacheable |
| **SSE** (server-sent events) | One-way updates, long jobs, a server/container you control (not plain Lambda + API GW REST) |
| **WebSocket API** | Serverless backend, many concurrent jobs, multi-step progress, or bidirectional messages |

Start with polling unless you have a reason. WebSockets add a connection registry,
cleanup, authorization on connect and a second API to operate.

## 2. Flow

```
browser ──wss──▶ $connect (authorizer validates token) ──▶ connections table
browser ──{"action":"subscribe","jobId":"j-1"}──▶ subscribe route ──▶ table: jobId → connectionId
browser ──POST /jobs──▶ REST API ──▶ SQS/Step Functions ──▶ worker Lambda
worker ──post_to_connection(progress 40%)──▶ API GW ──▶ browser
worker ──post_to_connection(done, resultUrl)──▶ browser
browser closes ──▶ $disconnect ──▶ delete row
```

Key decisions:

- **The worker never runs inside a WebSocket route Lambda.** Route integrations
  time out at 29 s. Route handlers only register, subscribe and answer small queries.
  OCR, PDF generation or partner calls run in a worker fed by SQS or Step Functions.
- **Subscribe by job id, not by trusting a client-supplied connection id.** A common
  pattern is a `getid` route that returns the connection id so the client can pass
  it to the REST API. That lets any caller push into any connection whose id it
  learns. Instead, the client subscribes to a job it owns; the subscribe handler
  checks ownership (user id from the authorizer context vs job owner).

## 3. Routes

```
RouteSelectionExpression: $request.body.action
$connect     → auth already done by authorizer; store {connectionId, userId, ttl}
$disconnect  → delete connection (best effort; not guaranteed to fire)
subscribe    → validate job ownership; store jobId on the connection item
$default     → reply with an error frame for unknown actions
```

## 4. Connection registry (DynamoDB)

| Attribute | Purpose |
|---|---|
| `connectionId` (PK) | API Gateway connection id |
| `userId` | From authorizer context; used for ownership checks |
| `jobId` (GSI partition key) | Lets the worker find subscribers of a job |
| `ttl` | Epoch seconds, `now + 2h` — the API Gateway maximum connection duration |

TTL deletion is lazy (can lag hours), so the worker must still handle stale ids.

## 5. Pushing from the worker (Python)

```python
import json, os
import boto3
from boto3.dynamodb.conditions import Key

table = boto3.resource("dynamodb").Table(os.environ["CONNECTIONS_TABLE"])
apigw = boto3.client("apigatewaymanagementapi", endpoint_url=os.environ["WS_CALLBACK_URL"])

def notify_job(job_id: str, payload: dict) -> None:
    items = table.query(IndexName="byJob", KeyConditionExpression=Key("jobId").eq(job_id))["Items"]
    data = json.dumps({"jobId": job_id, **payload}).encode()
    for item in items:
        try:
            apigw.post_to_connection(ConnectionId=item["connectionId"], Data=data)
        except apigw.exceptions.GoneException:
            table.delete_item(Key={"connectionId": item["connectionId"]})
```

- `WS_CALLBACK_URL` = `https://{apiId}.execute-api.{region}.amazonaws.com/{stage}`,
  injected by the template with `!Sub`, never assembled from a hard-coded API id.
- `GoneException` (410) means the client left without `$disconnect`; delete the row.
- Messages are limited to 128 KB. Send a short status plus a pre-signed URL for
  large results; never push full documents or personal data over the socket.
- Progress is a hint. Persist the authoritative job state (`jobs` table) so a client
  that reconnects can `GET /jobs/{id}` and resume.

## 6. Authorization on `$connect`

Browsers cannot set headers on a WebSocket handshake, so the token travels as a
query-string parameter (`wss://…?token=…`) or the `Sec-WebSocket-Protocol` header.
Use a REQUEST authorizer with `IdentitySource: [route.request.querystring.token]`
attached only to `$connect`. Other routes inherit the authorized connection.

- Use a **short-lived token** dedicated to the socket; query strings end up in logs.
- Return `userId` in the authorizer `context`; handlers read it from
  `event.requestContext.authorizer.userId`.
- Reject on `$connect` — it is the only point where you can refuse the connection.

## 7. IAM

The worker needs `execute-api:ManageConnections` on exactly this API and stage:

```yaml
Resource: !Sub arn:${AWS::Partition}:execute-api:${AWS::Region}:${AWS::AccountId}:${WebSocketApi}/${Environment}/POST/@connections/*
```

A common mistake is placing a literal API id and account id per environment in a
`Mappings` block; it breaks the moment the API is recreated.

## 8. Limits worth knowing

- Idle timeout 10 minutes → client sends a ping frame (`{"action":"ping"}`) every ~5 min.
- Maximum connection duration 2 hours → client reconnects and re-subscribes.
- `$disconnect` is best effort → TTL + `GoneException` cleanup are mandatory.

## Checklist

- [ ] Polling and SSE considered; WebSocket justified
- [ ] Heavy work runs in a worker, not a route handler
- [ ] Authorizer on `$connect` with a short-lived token; `userId` in context
- [ ] Clients subscribe to jobs they own; no client-supplied connection ids
- [ ] Connections table has TTL and a `jobId` GSI
- [ ] Worker deletes connections on `GoneException`
- [ ] `ManageConnections` scoped with `!Sub` to this API and stage
- [ ] Job state persisted; socket messages small, no PII
