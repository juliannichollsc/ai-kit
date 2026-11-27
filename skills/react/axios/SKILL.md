---
name: axios
description: Axios architecture and implementation best practices for TypeScript applications. Use when creating or refactoring HTTP clients, API modules, interceptors, auth flows, request cancellation, timeout policies, and transport error handling.
environments:
  - development
author: juliannichollsc
metadata:
  author: juliannichollsc
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# Axios Best Practices

Apply these rules when building or reviewing Axios-based networking code.

## When to Apply

- Creating shared HTTP client infrastructure
- Defining API modules in feature folders
- Adding authentication headers or token refresh flows
- Normalizing transport and server errors
- Introducing request logging or observability
- Wiring request cancellation in React or TanStack Query
- Reviewing timeout, retry, and response typing decisions

## Core Principles

- Keep transport concerns in the HTTP client layer
- Use separate Axios instances for different APIs or runtime policies
- Return typed data, not raw transport details
- Normalize errors once and handle them at the correct layer
- Pass `AbortSignal` through request boundaries to cancel obsolete work
- Never call Axios directly from UI components

## Recommended Structure

- `src/core/libs/http-client/` owns shared instances, factories, interceptors, config, and error normalization
- `src/features/*/api/` owns endpoint functions, request/response DTOs, and transport-to-domain mapping
- `src/features/*/domain/` owns schemas, domain types, and pure transformations
- UI and hooks consume feature APIs or TanStack Query hooks, not raw Axios calls

## Implementation Rules

### Instances

- Create one instance per API, auth model, or timeout policy
- Keep shared defaults in a factory instead of duplicating `axios.create(...)`
- Prefer explicit instance names such as `publicApiClient`, `privateApiClient`, or `reportingApiClient`
- Use per-request overrides only for true exceptions

### Interceptors

- Use request interceptors for auth headers, locale, tracing, idempotency keys, and safe request logging
- Use response interceptors for response unwrapping, error normalization, and controlled auth recovery
- Keep interceptors pure and focused on transport concerns
- Do not show toasts, open modals, or mix UI navigation into generic interceptors

### Timeouts

- Always set a default timeout
- Use stricter timeouts for interactive requests and longer ones for exports or batch jobs
- Treat timeouts as operational failures and normalize them consistently

### Error Handling

- Normalize Axios errors into a stable application error shape
- Handle transport concerns in the client layer, endpoint context in feature APIs, and presentation in UI/query consumers
- Preserve status code, code, message, and retriable metadata
- Avoid swallowing errors in interceptors unless the flow explicitly replaces them

### Type Safety

- Type request params, payloads, and returned data
- Prefer typed mappers over leaking backend DTOs into UI code
- Avoid `any` in client config, interceptors, and API modules
- Return domain-friendly types from feature APIs

### Cancellation

- Prefer `AbortController` and the Axios `signal` option over legacy cancel token patterns
- Thread `signal` through shared client helpers and feature API functions
- Cancel in-flight requests on unmount, dependency changes, or stale user interactions
- Use the signal provided by TanStack Query when available

## Do

- Centralize instance creation
- Keep auth and logging interceptors reusable
- Normalize errors into one typed contract
- Pass `signal` through every async boundary that supports cancellation
- Redact secrets from logs

## Do Not

- Create ad hoc Axios instances inside components
- Mix UI side effects into transport interceptors
- Return `AxiosResponse` objects from feature APIs
- Ignore timeout and cancellation behavior
- Spread error parsing logic across components

## Reference Guides

- [Instance Architecture](./docs/instance-architecture.md)
- [Error Handling](./docs/error-handling.md)
- [React Cancellation](./docs/react-cancellation.md)
