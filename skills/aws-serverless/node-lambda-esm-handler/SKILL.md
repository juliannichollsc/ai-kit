---
name: node-lambda-esm-handler
description: >
  Production patterns for Node.js 22 AWS Lambda functions written as ES modules:
  module-scope AWS SDK v3 clients, batched SSM preload, a typed error hierarchy
  mapped once in the handler, secure webhook receivers (HMAC verification,
  idempotency key, fast 202 hand-off to SNS/SQS), Jest with ESM mocking, ESLint
  flat config and dependency hygiene. Use when writing or reviewing a Node
  Lambda handler, webhook endpoint, utils/parameter.js, error classes or tests.
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Node.js Lambda — ESM Handler

## Reference docs

| Topic | Read |
|---|---|
| Error classes, status mapping, webhook signature + idempotency | `docs/errors-and-webhooks.md` |
| Jest with native ESM, mocking SDK v3, fixtures | `docs/testing-esm.md` |

## 1. Project shape

```
src/orders-webhook/
  package.json        "type": "module", engines.node >= 22
  index.js            export const handler
  services/           business logic (pure where possible)
  utils/
    config.js         SSM preload + getters
    errors.js         error hierarchy
    logger.js         JSON logger bound to the request id
  events/             sample events (fake data) for tests and local runs
  index.test.js
  eslint.config.js
```

```json
{
  "type": "module",
  "engines": { "node": ">=22" },
  "scripts": {
    "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js",
    "lint": "eslint ."
  },
  "dependencies": { "@aws-sdk/client-sns": "3.700.0" },
  "devDependencies": {
    "@eslint/js": "^9.0.0", "eslint": "^9.0.0", "globals": "^15.0.0",
    "jest": "^30.0.0", "aws-sdk-client-mock": "^4.0.0"
  }
}
```

- Lint and test tools are **devDependencies**. Listing `@eslint/js` under
  `dependencies` ships it in every deployment package.
- The Node 22 runtime bundles AWS SDK v3, but the bundled version changes
  without notice. Pin the clients you use in `dependencies` for reproducible
  builds; accept the slightly larger package.
- Commit `package-lock.json`; build with `npm ci --omit=dev`.

## 2. Module scope

```js
import { SNSClient, PublishCommand } from "@aws-sdk/client-sns";
import { createLogger } from "./utils/logger.js";
import { toHttpResponse, ValidationError } from "./utils/errors.js";

const sns = new SNSClient({});                       // reused across warm invocations
const TOPIC_ARN = requiredEnv("TOPIC_ARN");          // fail at init, not mid-request

function requiredEnv(name) {
  const value = process.env[name];
  if (!value) throw new Error(`Missing env var ${name}`);
  return value;
}
```

Clients, config and compiled schemas live at module scope. Top-level `await` is
supported in ESM Lambdas and runs during init — use it for one-time async setup
such as preloading parameters:

```js
import { preloadConfig } from "./utils/config.js";
await preloadConfig();     // init phase; failures surface as Init errors
```

## 3. Config via SSM paths

Env vars ending in `_SSM` hold **parameter paths**. Preload them in batches of
10 (the `GetParameters` limit) and fail loudly on missing names:

```js
import { SSMClient, GetParametersCommand } from "@aws-sdk/client-ssm";

const ssm = new SSMClient({});
const cache = new Map();

export async function preloadConfig() {
  const entries = Object.entries(process.env).filter(([k, v]) => k.endsWith("_SSM") && v);
  for (let i = 0; i < entries.length; i += 10) {
    const batch = entries.slice(i, i + 10);
    const res = await ssm.send(new GetParametersCommand({
      Names: batch.map(([, path]) => path), WithDecryption: true,
    }));
    if (res.InvalidParameters?.length) {
      throw new Error(`Missing SSM parameters: ${res.InvalidParameters.join(", ")}`);
    }
    for (const p of res.Parameters) cache.set(p.Name, p.Value);
  }
}

export function getConfig(envName) {
  const path = process.env[envName];
  if (!path || !cache.has(path)) throw new Error(`Config ${envName} not loaded`);
  return cache.get(path);
}
```

Never log the values; log the env var name or path when something is missing.

## 4. Handler shape

```js
export const handler = async (event, context) => {
  const log = createLogger(context.awsRequestId);
  try {
    const body = parseJson(event.body);            // throws ValidationError
    const result = await processOrder(body, { log });
    return { statusCode: 200, body: JSON.stringify(result) };
  } catch (err) {
    log.error("request_failed", { error: err.name, message: err.message });
    return toHttpResponse(err);                   // single place that maps errors
  }
};
```

- One `try/catch` at the edge; services throw typed errors and never build
  HTTP responses.
- Unknown errors become a generic 500 body. Stack traces go to logs only.
- **No dummy default event** in production code ("if body is empty, use this
  sample"): it turns a malformed request into a fake successful one. Samples
  belong in `events/`.
- For SQS triggers return `{ batchItemFailures }` instead of HTTP responses;
  for schedules, throw so the invocation is marked failed.

## 5. Outbound HTTP

Node 22 has global `fetch`. Always bound it:

```js
const res = await fetch(url, { signal: AbortSignal.timeout(8000), headers });
if (!res.ok) throw new UpstreamApiError("partner", res.status, await res.text());
```

Set the Lambda timeout above the sum of worst-case upstream timeouts, and
retry only idempotent calls (with jittered backoff).

## 6. ESLint flat config

```js
// eslint.config.js
import js from "@eslint/js";
import globals from "globals";

export default [
  { ignores: ["node_modules/", "coverage/", "dist/"] },
  js.configs.recommended,
  {
    files: ["**/*.js"],
    languageOptions: { ecmaVersion: 2024, sourceType: "module", globals: globals.node },
    rules: { "no-unused-vars": ["error", { argsIgnorePattern: "^_" }] },
  },
  { files: ["**/*.test.js"], languageOptions: { globals: globals.jest } },
];
```

## Checklist

- [ ] `"type": "module"`, Node ≥ 22, lockfile committed, `npm ci --omit=dev`
- [ ] Tooling in devDependencies; SDK clients pinned
- [ ] Clients and required env vars resolved at module scope
- [ ] SSM preloaded in batches of 10; `InvalidParameters` fails init
- [ ] Single error-mapping point; typed errors from services
- [ ] No fallback sample event in handler code
- [ ] Webhooks verify signatures and dedupe on the provider event id
- [ ] Every `fetch` has a timeout
- [ ] Tests run with `--experimental-vm-modules` and mock SDK clients
