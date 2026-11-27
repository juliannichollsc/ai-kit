# Errors and Webhook Receivers

## Error hierarchy

```js
// utils/errors.js
export class AppError extends Error {
  constructor(message, { code, statusCode = 500, details, cause } = {}) {
    super(message, { cause });
    this.name = this.constructor.name;
    this.code = code ?? "INTERNAL_ERROR";
    this.statusCode = statusCode;
    this.details = details;
  }
}

export class ValidationError extends AppError {
  constructor(message, details) {
    super(message, { code: "VALIDATION_ERROR", statusCode: 400, details });
  }
}

export class UnauthorizedError extends AppError {
  constructor(message = "Invalid signature") {
    super(message, { code: "UNAUTHORIZED", statusCode: 401 });
  }
}

export class ConflictError extends AppError {
  constructor(message, details) {
    super(message, { code: "CONFLICT", statusCode: 409, details });
  }
}

export class UpstreamApiError extends AppError {
  constructor(apiName, upstreamStatus, upstreamBody) {
    super(`${apiName} request failed with ${upstreamStatus}`, {
      code: `${apiName.toUpperCase()}_REQUEST_FAILED`,
      statusCode: 502,
      details: { upstreamStatus, upstreamBody: String(upstreamBody).slice(0, 500) },
    });
  }
}

export function toHttpResponse(err) {
  const known = err instanceof AppError && err.statusCode < 500;
  return {
    statusCode: err instanceof AppError ? err.statusCode : 500,
    headers: { "content-type": "application/json" },
    body: JSON.stringify({
      code: err instanceof AppError ? err.code : "INTERNAL_ERROR",
      message: known ? err.message : "Internal server error",
    }),
  };
}
```

- 4xx messages are safe to return; 5xx bodies are generic. Details stay in logs.
- Truncate upstream bodies before logging — they can be large or contain data
  you should not retain.
- Use `cause` to keep the original error chain for debugging.

## Webhook receiver

Goal: **authenticate, validate, dedupe, enqueue, answer fast.** Providers retry
on timeouts, so heavy work in the receiver produces duplicates.

```js
import crypto from "node:crypto";
import { SNSClient, PublishCommand } from "@aws-sdk/client-sns";
import { getConfig } from "./utils/config.js";
import { toHttpResponse, UnauthorizedError, ValidationError } from "./utils/errors.js";
import { createLogger } from "./utils/logger.js";

const sns = new SNSClient({});

function rawBody(event) {
  return event.isBase64Encoded ? Buffer.from(event.body ?? "", "base64")
                               : Buffer.from(event.body ?? "", "utf8");
}

function verifySignature(raw, headers) {
  const received = headers["x-signature"] ?? headers["X-Signature"];
  const timestamp = headers["x-timestamp"] ?? headers["X-Timestamp"];
  if (!received || !timestamp) throw new UnauthorizedError("Missing signature");
  if (Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) {
    throw new UnauthorizedError("Stale request");            // replay window
  }
  const expected = crypto
    .createHmac("sha256", getConfig("WEBHOOK_SECRET_SSM"))
    .update(`${timestamp}.`).update(raw)
    .digest("hex");
  const a = Buffer.from(expected, "hex");
  const b = Buffer.from(String(received), "hex");
  if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
    throw new UnauthorizedError();
  }
}

export const handler = async (event, context) => {
  const log = createLogger(context.awsRequestId);
  try {
    const raw = rawBody(event);
    verifySignature(raw, event.headers ?? {});

    let payload;
    try { payload = JSON.parse(raw.toString("utf8")); }
    catch { throw new ValidationError("Body is not valid JSON"); }

    const { id: eventId, type, data } = payload;
    if (!eventId || !type || !data?.orderRef) {
      throw new ValidationError("Missing id, type or data.orderRef");
    }

    await sns.send(new PublishCommand({
      TopicArn: process.env.TOPIC_ARN,
      Message: JSON.stringify(payload),
      MessageGroupId: String(data.orderRef),        // FIFO: order per entity
      MessageDeduplicationId: String(eventId),      // provider id, NOT our request id
      MessageAttributes: { type: { DataType: "String", StringValue: type } },
    }));

    log.info("webhook_accepted", { eventId, type });
    return { statusCode: 202, body: JSON.stringify({ accepted: true }) };
  } catch (err) {
    log.warn("webhook_rejected", { error: err.name, message: err.message });
    return toHttpResponse(err);
  }
};
```

Key decisions:

- **Verify on the raw bytes.** Re-serializing parsed JSON changes whitespace and
  key order; the HMAC no longer matches. Use the exact scheme your provider
  documents (header names, what is signed, hex vs base64).
- **`timingSafeEqual`**, with a length check first (it throws on mismatch).
- **Replay window**: reject timestamps older than a few minutes.
- **Dedup key = the provider's event id.** Using the API Gateway request id is a
  common bug: every provider retry gets a new request id, so duplicates pass.
  FIFO SNS/SQS dedupe for 5 minutes; for longer windows, also enforce a unique
  constraint on the event id where the event is persisted.
- **MessageGroupId = the business entity id** (order, customer). Too coarse
  (one constant group) serializes everything; too fine (random) loses ordering.
- **202 Accepted** means "queued", which is the truth. Do the real work in the
  queue consumer with retries and a DLQ.
- Message attributes enable SNS subscription filter policies so each consumer
  queue receives only the event types it handles.
- If the provider cannot sign requests, put the endpoint behind an API key
  usage plan or an IP allowlist (resource policy) — never leave it open.

## Status codes to return

| Situation | Status |
|---|---|
| Accepted and enqueued | 202 |
| Duplicate already accepted (if you detect it) | 200 (idempotent success) |
| Bad signature / missing auth | 401 |
| Malformed body / missing fields | 400 |
| Queue publish failed | 500 (provider will retry — desired) |

Returning 2xx on a publish failure loses the event; returning 4xx on a transient
error stops provider retries. Map deliberately.
