# OpenAPI Template for API Gateway

## Compact path example

`openapi/orders-api.yaml`, rendered with `templatefile()`:

```yaml
openapi: 3.0.1
info:
  title: "${api_title}"
  version: "1.0"
x-amazon-apigateway-binary-media-types:
  - multipart/form-data
x-amazon-apigateway-gateway-responses:
  DEFAULT_4XX:
    responseParameters:
      gatewayresponse.header.Access-Control-Allow-Origin: "'${cors_origin}'"
      gatewayresponse.header.Access-Control-Allow-Headers: "'Content-Type,Authorization'"
  DEFAULT_5XX:
    responseParameters:
      gatewayresponse.header.Access-Control-Allow-Origin: "'${cors_origin}'"
      gatewayresponse.header.Access-Control-Allow-Headers: "'Content-Type,Authorization'"
paths:
  /orders/{orderId}:
    options:
      parameters:
        - { name: orderId, in: path, required: true, schema: { type: string } }
      responses:
        "200":
          description: CORS preflight
          headers:
            Access-Control-Allow-Origin: { schema: { type: string } }
            Access-Control-Allow-Methods: { schema: { type: string } }
            Access-Control-Allow-Headers: { schema: { type: string } }
      x-amazon-apigateway-integration:
        type: mock
        requestTemplates:
          application/json: '{"statusCode": 200}'
        responses:
          default:
            statusCode: "200"
            responseParameters:
              method.response.header.Access-Control-Allow-Origin: "'${cors_origin}'"
              method.response.header.Access-Control-Allow-Methods: "'GET,PATCH,OPTIONS'"
              method.response.header.Access-Control-Allow-Headers: "'Content-Type,Authorization'"
    get:
      operationId: getOrder
      parameters:
        - { name: orderId, in: path, required: true, schema: { type: string } }
      responses:
        "200": { description: OK }
      x-amazon-apigateway-integration:
        type: http_proxy
        httpMethod: GET
        uri: "http://${backend_host}:${backend_port}/orders/{orderId}"
        connectionType: VPC_LINK
        connectionId: "${vpc_link_id}"
        requestParameters:
          integration.request.path.orderId: method.request.path.orderId
        passthroughBehavior: when_no_match
        timeoutInMillis: 29000
```

### Rules that bite

- **Path parameters** must be declared on the method *and* mapped with
  `integration.request.path.<name>`; otherwise the backend receives the literal `{orderId}`.
- `http_proxy` passes headers, query string and body through and returns the backend's status
  and headers untouched — the app itself must emit CORS headers on real responses
  (see `cors-and-gateway-responses.md`).
- Integration timeout max is 29 s by default. Long work belongs in a queue
  (`terraform-aws-messaging-events`), not a synchronous call.
- Greedy catch-all `/{proxy+}` with `ANY` is acceptable for internal-only APIs but loses
  per-route throttling, docs and request validation. Prefer explicit paths for public APIs.

## Escaping in `templatefile`

`templatefile` interprets `${...}` and `%{...}`. API Gateway uses `$context.x` and
`$input.x` (no braces — safe), but stage variables use braces:

| You want in the rendered YAML | Write in the template |
|---|---|
| `${stageVariables.backend}` | `$${stageVariables.backend}` |
| `%{` literal | `%%{` |

Any template variable referenced but not passed fails `terraform plan` — good, it catches typos.

## Generating instead of hand-writing

Let the application be the source of truth for paths and schemas; let a script add the AWS
extensions. Sketch (Node, runs in CI after `npm run build`):

```js
// scripts/apigw-openapi.mjs  — usage: node apigw-openapi.mjs swagger.json > orders-api.yaml
import { readFileSync } from 'node:fs';
import { stringify } from 'yaml';

const spec = JSON.parse(readFileSync(process.argv[2], 'utf8'));
const cors = (methods) => ({
  'method.response.header.Access-Control-Allow-Origin': "'${cors_origin}'",
  'method.response.header.Access-Control-Allow-Methods': `'${methods},OPTIONS'`,
  'method.response.header.Access-Control-Allow-Headers': "'Content-Type,Authorization'",
});

for (const [path, ops] of Object.entries(spec.paths)) {
  const params = [...path.matchAll(/\{(\w+)\}/g)].map((m) => m[1]);
  const verbs = Object.keys(ops).map((v) => v.toUpperCase());
  for (const [verb, op] of Object.entries(ops)) {
    op['x-amazon-apigateway-integration'] = {
      type: 'http_proxy',
      httpMethod: verb.toUpperCase(),
      uri: `http://\${backend_host}:\${backend_port}${path}`,
      connectionType: 'VPC_LINK',
      connectionId: '${vpc_link_id}',
      requestParameters: Object.fromEntries(
        params.map((p) => [`integration.request.path.${p}`, `method.request.path.${p}`]),
      ),
    };
  }
  ops.options = {
    parameters: params.map((p) => ({ name: p, in: 'path', required: true, schema: { type: 'string' } })),
    responses: { 200: { description: 'CORS preflight', headers: Object.fromEntries(
      ['Origin', 'Methods', 'Headers'].map((h) => [`Access-Control-Allow-${h}`, { schema: { type: 'string' } }]),
    ) } },
    'x-amazon-apigateway-integration': {
      type: 'mock',
      requestTemplates: { 'application/json': '{"statusCode": 200}' },
      responses: { default: { statusCode: '200', responseParameters: cors(verbs.join(',')) } },
    },
  };
}
spec.info.title = '${api_title}';
process.stdout.write(stringify(spec));
```

The OPTIONS response declares the three headers under `responses.200.headers`; API Gateway
rejects a `responseParameters` mapping to an undeclared header. Commit the generated file so
reviewers see route changes in the PR.
