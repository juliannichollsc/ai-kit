# ai-skills

A curated library of **subagents** and **skills** for AI coding assistants (Claude Code and compatible tools), distilled from real production work across frontend, backend, data and cloud stacks.

Each skill packages a proven pattern — what to do, why, and the pitfalls — so an agent applies it consistently instead of improvising.

## Contents

| Type | Count | Path |
|---|---|---|
| Agents | 7 | [`agents/`](agents/) |
| Skills | 84 | [`skills/`](skills/) |

## Agents

| Agent | Role |
|---|---|
| `main-orchestrator` | Entry point: routes each request to the right specialist |
| `technical-implementation-agent` | Features, bug fixes, refactors, API integration |
| `code-reviewer` | Quality, architecture and convention review |
| `tester-jest` | Jest / RTL test design, coverage and mocking strategy |
| `ui-agent` | Components, Tailwind, accessibility, design systems |
| `doc-researcher` | Answers questions from a project's local `docs/` |
| `web-researcher` | Up-to-date external docs, RFCs and best practices |

## Skills

| Category | Skills |
|---|---|
| **Angular** | auth-session-lifecycle, canvas-data-visualization, gis-map-engine, http-functional-interceptors, pnpm-packagemanager-ci-conflict, session-persistence-hydration, signals-state-management, standalone-lazy-loading |
| **React** | axios |
| **React Native** | axios-token-refresh-interceptor, custom-fonts, design-token-system, facebook-oauth, font-scale-lock, google-oauth, network-aware-ux, orientation-lock, responsive-system, session-lifecycle, websocket-singleton-service, websocket-global-event-orchestration, zustand-persisted-store-architecture |
| **Web Components** | floating-ui-anchored-positioning, form-associated-custom-elements, stencil-tailwind-build, storybook-web-components, theming-css-custom-properties |
| **StencilJS** | stenciljs-vite-production |
| **NestJS / TypeORM** | auth-guard-public-decorator, async-local-storage, audit-trail, auth-jwt-guard, aws-dynamodb, best-practices, docker-multistage, grpc-exception-mapping, grpc-proto, i18n, oauth, opentelemetry, otp-policy-engine, redis-cache, pdf-email-notifications, raw-sql-patterns, stored-procedure-repository, swagger-error-decorators, tester-jest, typeorm-best-practices |
| **Odoo** | api-integration, appointment-enterprise, crm-extensions, documents-enterprise, helpdesk-enterprise, multi-company, owl-js, payments, project-deals, security-roles, website-forms |
| **PostgreSQL** | append-only-ledger-patterns, safe-data-operations, schema-migrations, transactional-inbox |
| **Python** | pytest-testcontainers-postgres, decimal-money |
| **AWS Serverless** | sam-multi-lambda-project, sns-sqs-fifo-pipeline, node-lambda-esm-handler, python-lambda-service-architecture, websocket-progress-notifications |
| **Terraform on AWS** | foundations, networking, ecs-fargate-service, api-gateway-openapi, data-stores, messaging-events, iam-github-oidc, secrets-management, observability-otel, static-site-cloudfront, ci-github-actions |
| **Engineering** | senior-engineer-mindset, spec-driven-design-docs, docs-reconciliation |

## Structure

```
agents/<agent>.md                 # subagent definition (frontmatter + system prompt)
skills/<category>/<skill>/
  SKILL.md                        # entry point: when to use, rules, checklist
  docs/*.md                       # deeper references loaded on demand
```

Every `SKILL.md` starts with YAML frontmatter (`name`, `description`, `author`, `metadata`). The `description` tells the agent **when** to load the skill; the body stays short and links to `docs/` for detail.

## Usage

**Claude Code** — copy or symlink what you need into your project (or `~/.claude/` for all projects):

```bash
git clone git@github.com:juliannichollsc/ai-skills.git ~/ai-skills

# a whole category
ln -s ~/ai-skills/skills/nestjs/* .claude/skills/

# a single skill / agent
ln -s ~/ai-skills/skills/postgres/postgres-schema-migrations .claude/skills/
ln -s ~/ai-skills/agents/code-reviewer.md .claude/agents/
```

**Other assistants** — skills are plain Markdown; point your tool's rules/context mechanism at the relevant `SKILL.md`.

## Conventions

- **Original work only.** Third-party skills are installed from their own repositories, not vendored here.
- **No proprietary data.** Examples use a neutral e-commerce domain (orders, invoices, customers) and placeholder identifiers.
- **Focused files.** One pattern per skill; detail lives in `docs/`.
- **English** file names and content.

## Author

**Julián Nicholls** — [@juliannichollsc](https://github.com/juliannichollsc)
