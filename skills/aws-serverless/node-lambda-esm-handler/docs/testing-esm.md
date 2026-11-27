# Testing ESM Lambdas with Jest

## Why the flag

Jest's ESM support is still behind `--experimental-vm-modules`. With
`"type": "module"` and no Babel transform:

```json
{
  "scripts": { "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js" },
  "jest": { "testEnvironment": "node", "transform": {} }
}
```

`jest.mock()` hoisting does **not** work for ES modules. Two options:

1. `jest.unstable_mockModule()` + dynamic `import()` after the mock.
2. `aws-sdk-client-mock` — intercepts `client.send()` for SDK v3 clients
   without module mocking. Preferred for AWS calls.

## Option A — aws-sdk-client-mock (recommended for SDK calls)

```js
import { jest } from "@jest/globals";
import crypto from "node:crypto";
import { mockClient } from "aws-sdk-client-mock";
import { SNSClient, PublishCommand } from "@aws-sdk/client-sns";

process.env.TOPIC_ARN = "arn:aws:sns:us-east-1:123456789012:orders-events.fifo";

await jest.unstable_mockModule("./utils/config.js", () => ({
  getConfig: () => "test-secret",
  preloadConfig: async () => {},
}));

const snsMock = mockClient(SNSClient);
const { handler } = await import("./index.js");
const sampleEvent = (await import("./events/order-created.json", { with: { type: "json" } })).default;

function signed(body, secret = "test-secret") {
  const ts = Math.floor(Date.now() / 1000).toString();
  const sig = crypto.createHmac("sha256", secret).update(`${ts}.`).update(body).digest("hex");
  return { body, headers: { "x-signature": sig, "x-timestamp": ts }, isBase64Encoded: false };
}

describe("orders webhook", () => {
  beforeEach(() => snsMock.reset());

  test("accepts a signed event and dedupes on provider id", async () => {
    snsMock.on(PublishCommand).resolves({ MessageId: "m-1" });
    const res = await handler(signed(JSON.stringify(sampleEvent)), { awsRequestId: "r-1" });

    expect(res.statusCode).toBe(202);
    const input = snsMock.commandCalls(PublishCommand)[0].args[0].input;
    expect(input.MessageDeduplicationId).toBe(sampleEvent.id);
    expect(input.MessageGroupId).toBe(sampleEvent.data.orderRef);
  });

  test("rejects a tampered body with 401", async () => {
    const req = signed(JSON.stringify(sampleEvent));
    req.body = req.body.replace("ORD", "XXX");
    const res = await handler(req, { awsRequestId: "r-2" });
    expect(res.statusCode).toBe(401);
    expect(snsMock.commandCalls(PublishCommand)).toHaveLength(0);
  });

  test("returns 500 when publish fails so the provider retries", async () => {
    snsMock.on(PublishCommand).rejects(new Error("throttled"));
    const res = await handler(signed(JSON.stringify(sampleEvent)), { awsRequestId: "r-3" });
    expect(res.statusCode).toBe(500);
    expect(JSON.parse(res.body).message).toBe("Internal server error");
  });
});
```

## Option B — unstable_mockModule for your own modules

```js
import { jest } from "@jest/globals";

const fetchOrder = jest.fn();
await jest.unstable_mockModule("./services/partner-client.js", () => ({ fetchOrder }));

const { buildOrder } = await import("./services/order-builder.js");

test("maps partner payload", async () => {
  fetchOrder.mockResolvedValue({ ref: "ORD-1", total: "10.50" });
  await expect(buildOrder("ORD-1")).resolves.toMatchObject({ orderRef: "ORD-1" });
});
```

Rules:

- Register mocks **before** importing the module under test, always with
  `await import()` afterwards.
- Mock at the boundary you own (your client module), not deep internals.
- Do not depend on `Client.mock.results[0]` to reach an instance created at
  module load — it couples the test to construction order. `aws-sdk-client-mock`
  avoids this.

## Fixtures

- `events/*.json` hold **fake** payloads shaped like the real provider events.
  Never paste production payloads: they contain personal data and real IDs.
- Use obviously fake identifiers (`ORD-0001`, account `123456789012`).
- Keep one fixture per event type plus edge cases (missing fields, extra fields,
  unicode, very large amounts).

## What to cover

| Case | Expectation |
|---|---|
| Valid signed event | 202, one publish, correct group + dedup ids |
| Bad / missing signature, stale timestamp | 401, no publish |
| Invalid JSON, missing required fields | 400, no publish |
| Upstream/queue failure | 500, generic body, error logged |
| Duplicate delivery | Same dedup id → idempotent downstream |
| SQS consumer partial failure | Only failed `messageId`s in `batchItemFailures` |

## Coverage and CI

```bash
npm ci
npm run lint
npm test -- --coverage --coverageThreshold='{"global":{"lines":80}}'
```

Run per Lambda directory in a CI matrix; each function has its own lockfile.
