# User Authentication Design Spec

## Context

This project is a FastAPI REST API for ecommerce inventory management. This spec
defines a v1 authentication system using JWT access tokens only (no refresh flow)
and aligns with the repository constitution:
- API-first contracts
- Test-first delivery
- Security by default
- Async throughout
- Observability by default

## Goals

- Implement core auth endpoints: `POST /auth/register`, `POST /auth/login`,
  `GET /auth/me`.
- Use bearer access token auth with 24-hour token lifetime.
- Keep endpoint authorization default-protected unless explicitly public.
- Enforce role checks via database lookup on each protected request.
- Add structured logs and metrics for auth flows and protected endpoints.

## Out of Scope (v1)

- Refresh token issuance, storage, rotation, or revocation.
- Cookie-based auth/session handling.
- Password reset, email verification, and MFA.
- External identity provider integration (OAuth/OIDC).

## Decisions Captured

- Auth model: JWT access token only.
- Token transport: token returned in JSON and sent via
  `Authorization: Bearer <token>`.
- Client behavior: token stored in local storage by client.
- Access token TTL: 24 hours.
- Role enforcement: resolve user identity from JWT, then load role from DB per
  request (no role trust from token claims).

## API Contract Policy

Public endpoints are explicitly allowlisted:
- `GET /`
- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/login-form`
- `GET /products`
- `GET /products/{product_id}`

All endpoints not listed above are protected by default.

## Architecture and Component Boundaries

### 1) Auth API Layer
- Route handlers are thin and schema-driven.
- Endpoints:
  - `POST /auth/register`
  - `POST /auth/login`
  - `GET /auth/me` (protected)

### 2) Auth Service Layer
- Handles password hashing/verification.
- Creates and validates JWT access tokens.
- Resolves authenticated principal identity.

### 3) Authorization Dependencies
- Validates bearer token format and cryptographic signature.
- Validates token expiry.
- Loads user by subject claim.
- Loads role from DB on each protected request.
- Applies route-level policy (e.g. admin-only, owner-or-admin, customer).

### 4) Data Access Layer
- Repository-style user access boundary for async DB interactions.
- Keeps route and service layers independent of storage details.

### 5) Cross-Cutting Observability
- Structured logs emitted for auth and protected route outcomes.
- Request/latency/error metrics emitted for each endpoint invocation.

## Endpoint Flows

### `POST /auth/register`
1. Validate request payload.
2. Check if email already exists.
3. Hash password and create user with default role `customer`.
4. Issue JWT access token (24h).
5. Return `{ access_token, token_type, user }`.

### `POST /auth/login`
1. Validate credentials payload.
2. Lookup user by email.
3. Verify password hash.
4. Issue JWT access token (24h).
5. Return `{ access_token, token_type, user }`.

### `GET /auth/me`
1. Require bearer token.
2. Validate token and extract subject.
3. Lookup current user in DB.
4. Return `{ id, email, full_name, role, created_at }`.

## Error Handling

- `400`: request validation failures.
- `401`: missing, malformed, invalid, or expired bearer token.
- `403`: authenticated but unauthorized role/ownership.
- `404`: resource not found (without leaking sensitive existence details).
- `409`: register attempt with duplicate email.
- `500`: unexpected internal failure with sanitized error response.

Security constraints:
- Passwords never returned in any response.
- Secrets loaded only from environment.
- No sensitive secrets in logs.

## Async Requirements

- All request-path I/O is non-blocking.
- DB and external calls in auth path use async drivers/clients.
- No synchronous DB access or blocking calls in auth handlers/dependencies.

## Observability Requirements

Every auth/protected endpoint must emit:
- Structured logs with: `request_id`, `path`, `method`, `user_id` (when known),
  `status_code`, `outcome`, `latency_ms`.
- Metrics for:
  - request counts by route/status
  - auth failures by reason
  - p50/p95/p99 latency on auth and protected routes

## Testing Strategy (Test-First)

### Unit Tests
- Password hashing and verification behavior.
- JWT creation and token validation behavior.
- Auth dependency behavior for missing/invalid/expired tokens.

### Integration Tests
- Register success.
- Register duplicate email conflict.
- Login success.
- Login invalid credentials.
- `/auth/me` success with valid token.
- `/auth/me` unauthorized with invalid/expired token.
- Protected route role enforcement (`403` vs allowed status).

### Contract Tests
- Auth endpoint schemas and status codes match contract.
- Public allowlist routes are accessible without auth.
- Non-allowlisted routes are auth-protected by default.

## Rollout Notes

- Start with auth core endpoints and dependency wiring.
- Apply protected-by-default policy progressively across existing routes.
- Keep contract docs synchronized for any auth policy changes.
