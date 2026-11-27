# CORS and Gateway Responses

A browser call through API Gateway touches **three** places that may need CORS headers.
Missing any one produces the same opaque browser error, so check all three.

| Response produced by | Example | Where headers come from |
|---|---|---|
| Preflight `OPTIONS` | Browser before a non-simple request | `mock` integration in the spec |
| Your backend | 200, 404, 422 from the app | The app (proxy integration passes them through) |
| API Gateway itself | 403 missing route, 401 authorizer, 429 throttle, 502/504 backend down | `x-amazon-apigateway-gateway-responses` |

The third row is the one usually forgotten: when the backend is down, the 504 has no CORS
header, the browser hides the real status, and the frontend reports "CORS error" instead
of "service unavailable".

## Gateway responses

```yaml
x-amazon-apigateway-gateway-responses:
  DEFAULT_4XX:
    responseParameters:
      gatewayresponse.header.Access-Control-Allow-Origin: "'${cors_origin}'"
      gatewayresponse.header.Access-Control-Allow-Headers: "'Content-Type,Authorization'"
      gatewayresponse.header.Access-Control-Allow-Methods: "'GET,POST,PUT,PATCH,DELETE,OPTIONS'"
  DEFAULT_5XX:
    responseParameters:
      gatewayresponse.header.Access-Control-Allow-Origin: "'${cors_origin}'"
      gatewayresponse.header.Access-Control-Allow-Headers: "'Content-Type,Authorization'"
      gatewayresponse.header.Access-Control-Allow-Methods: "'GET,POST,PUT,PATCH,DELETE,OPTIONS'"
```

Use the `gatewayresponse.header.*` prefix here. `method.response.header.*` is for method
integrations and is silently ignored in gateway responses.

Equivalent in HCL if you prefer it outside the spec:

```hcl
resource "aws_api_gateway_gateway_response" "default_5xx" {
  rest_api_id   = aws_api_gateway_rest_api.orders.id
  response_type = "DEFAULT_5XX"
  response_parameters = {
    "gatewayresponse.header.Access-Control-Allow-Origin" = "'${local.cors_origin}'"
  }
}
```

Pick one place (spec **or** HCL), not both — they overwrite each other on every deploy.

## Allowed origin

- Header values are **single-quoted string literals inside a YAML string**: `"'https://app.example.com'"`.
- A response may carry exactly **one** origin. For several frontends, either put them behind
  one domain, or let the backend echo a validated `Origin` (proxy integration) and keep the
  mock/gateway responses on the primary origin.
- `'*'` is acceptable only for anonymous, cookie-less public APIs. With
  `Access-Control-Allow-Credentials: 'true'` browsers reject `*` outright.
- Inject the origin per environment (`https://app.${local.base_domain}`) — a production API
  answering a staging origin is a CSRF-shaped hole.

## Allowed headers

List what the frontend actually sends: `Content-Type`, `Authorization`, plus any custom ones
(`X-Request-Id`, `X-Tenant-Id`). Keep the list identical in the mock OPTIONS response, gateway
responses and the backend's CORS config. A header missing in one of them fails only for the
requests that use it — the hardest variant to debug.

## Backend side (NestJS example)

```ts
app.enableCors({
  origin: process.env.CORS_ORIGINS.split(','),   // same values Terraform injects
  credentials: true,
  allowedHeaders: ['Content-Type', 'Authorization'],
});
```

Pass `CORS_ORIGINS` through the task definition `environment` from the same Terraform local
used in the spec, so both sides change together.

## Debugging

```bash
# Preflight
curl -si -X OPTIONS https://api.orders.example.com/orders/1 \
  -H 'Origin: https://app.example.com' \
  -H 'Access-Control-Request-Method: GET' | grep -i access-control

# Gateway-generated error (unknown route) must still carry the header
curl -si https://api.orders.example.com/does-not-exist \
  -H 'Origin: https://app.example.com' | grep -i access-control
```

Then read the stage access log: `integrationError` / `integrationStatus` tell you whether the
request reached the NLB at all.
