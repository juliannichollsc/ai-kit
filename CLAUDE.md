# ai-skills

Librería personal de agentes especialistas y skills para proyectos TypeScript — React, React Native, Angular, Web Components (frontend), NestJS/TypeORM (backend), Odoo e infraestructura AWS con Terraform. Diseñada para ser consumida como fuente de subagentes y skills desde proyectos que la referencian.

## Estructura

```
agents/              → Subagentes especialistas (personas con system prompt propio)
skills/
  angular/           → Auth, canvas, GIS, signals, lazy loading, CI con pnpm…
  aws-serverless/    → SAM multi-Lambda, SNS/SQS FIFO, WebSocket, Lambdas Python y Node ESM
  engineering/       → Mentalidad senior, reconciliación de docs, spec → plan → ADR
  nestjs/            → Auth, JWT, gRPC, i18n, Redis, OTel, DynamoDB, auditoría…
  odoo/              → CRM, helpdesk, appointments, multi-company, OWL, pagos…
  postgres/          → Inbox transaccional, migraciones expand/contract, operaciones seguras, ledger
  python/            → Testcontainers + pytest, dinero con Decimal
  react/             → Axios
  react-native/      → OAuth, fonts, design tokens, WebSockets, Zustand…
  stenciljs/         → StencilJS + Vite
  terraform/         → AWS: foundations, red, ECS Fargate, API Gateway, CloudFront, datos, eventos, IAM/OIDC, secretos, CI, OTel
  web-components/    → Floating UI, FACE, Stencil + Tailwind, Storybook, theming
```

## Agentes disponibles

| Agente | Rol | Cuándo usar |
|---|---|---|
| `main-orchestrator` | Orquestador principal | Entry point obligatorio para todo request |
| `technical-implementation-agent` | Implementación técnica | Features, bug fixes, refactors, API integration |
| `code-reviewer` | Senior frontend engineer | Review de calidad, arquitectura, convenciones React/TS |
| `tester-jest` | Senior test engineer | Jest, RTL, cobertura, factories, mocking strategy |
| `ui-agent` | UI/UX engineer | Componentes, Tailwind, accesibilidad, design system |
| `doc-researcher` | Investigador de docs locales | Preguntas sobre `docs/` del proyecto |
| `web-researcher` | Investigador web | Documentación externa, RFCs, best practices actuales |

Los agentes no se invocan entre sí. El orquestador o el usuario son quienes componen.

## Skills disponibles

| Carpeta | Skills incluidas |
|---|---|
| `angular/` | auth-session-lifecycle, canvas-data-visualization, gis-map-engine, http-functional-interceptors, pnpm-packagemanager-ci-conflict, session-persistence-hydration, signals-state-management, standalone-lazy-loading |
| `aws-serverless/` | aws-sam-multi-lambda-project, aws-sns-sqs-fifo-pipeline, node-lambda-esm-handler, python-lambda-service-architecture, websocket-progress-notifications |
| `engineering/` | docs-reconciliation, senior-engineer-mindset, spec-driven-design-docs |
| `nestjs/` | auth-guard-public-decorator, nestjs-async-local-storage, nestjs-audit-trail, nestjs-auth-jwt-guard, nestjs-aws-dynamodb, nestjs-best-practices, nestjs-docker-multistage, nestjs-grpc-exception-mapping, nestjs-grpc-proto, nestjs-i18n, nestjs-oauth, nestjs-opentelemetry, nestjs-otp-policy-engine, nestjs-redis-cache, pdf-email-notifications, raw-sql-patterns, stored-procedure-repository, swagger-error-decorators, tester-jest, typeorm-best-practices |
| `odoo/` | odoo-api-integration, odoo-appointment-enterprise, odoo-crm-extensions, odoo-documents-enterprise, odoo-helpdesk-enterprise, odoo-multi-company, odoo-owl-js, odoo-payments, odoo-project-deals, odoo-security-roles, odoo-website-forms |
| `postgres/` | append-only-ledger-patterns, postgres-safe-data-operations, postgres-schema-migrations, postgres-transactional-inbox |
| `python/` | pytest-testcontainers-postgres, python-decimal-money |
| `react/` | axios |
| `react-native/` | axios-token-refresh-interceptor, react-native-custom-fonts, react-native-design-token-system, react-native-facebook-oauth, react-native-font-scale-lock, react-native-google-oauth, react-native-network-aware-ux, react-native-orientation-lock, react-native-responsive-system, react-native-session-lifecycle, react-native-websocket-singleton-service, websocket-global-event-orchestration, zustand-persisted-store-architecture |
| `stenciljs/` | stenciljs-vite-production |
| `terraform/` | terraform-aws-api-gateway-openapi, terraform-aws-data-stores, terraform-aws-ecs-fargate-service, terraform-aws-foundations, terraform-aws-iam-github-oidc, terraform-aws-messaging-events, terraform-aws-networking, terraform-aws-observability-otel, terraform-aws-secrets-management, terraform-aws-static-site-cloudfront, terraform-ci-github-actions |
| `web-components/` | floating-ui-anchored-positioning, form-associated-custom-elements, stencil-tailwind-build, storybook-web-components, theming-css-custom-properties |

## Convenciones de esta librería

- Todas las skills tienen firma `author: juliannichollsc` (también en `metadata.author`)
- Solo se incluyen skills de autoría propia; las de terceros se instalan desde su repositorio original
- Identificadores de dominio en español donde el proyecto backend los usa (Pedido, etc.)
- Los agentes de `agents/` siguen el contrato: `name`, `description`, `tools`, `model`, `color`, `memory`

## Cómo referenciar desde un proyecto

En el `CLAUDE.md` del proyecto consumidor, apunta a los agentes y skills de esta librería:

```markdown
## Agentes
Agent definitions: `<ruta-a-ai-skills>/agents/`

## Skills de referencia
- NestJS: `<ruta-a-ai-skills>/skills/nestjs/`
```
