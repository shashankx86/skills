# Technical Documentation Blueprints

Pick only the templates needed for the project. Keep headings plain and scannable.

## 1. Docs Hub (`docs/README.md`)

~~~markdown
# Documentation

Index of technical docs for <project-name>.

## Start Here

- [Getting Started](getting-started.md) - Set up locally and run your first request.
- [Architecture Overview](architecture.md) - System components, data flow, and boundaries.

## How-To Guides

- [Guide Name](guides/guide-name.md) - Specific task solved.

## Reference

- [Configuration](reference/configuration.md) - Environment variables, config files, and defaults.
- [API Reference](reference/api.md) - Endpoints, payloads, auth, and error codes.

## Operations & Decisions

- [Runbooks](runbooks/README.md) - Deployment, backup, and incident procedures.
- [Troubleshooting](troubleshooting.md) - Known errors, causes, and fixes.
- [Architecture Decisions (ADRs)](adr/README.md) - Why key design choices were made.
~~~

## 2. Architecture Overview (`docs/architecture.md`)

~~~markdown
# Architecture

<2-3 sentence summary of system boundaries, core responsibilities, and runtime model.>

## High-Level Diagram

```mermaid
flowchart LR
  Client --> API[API Server]
  API --> DB[(Primary DB)]
  API --> Queue[(Job Queue)]
  Queue --> Worker[Background Worker]
```

## Components

| Component | Path | Responsibility | Owns State? |
|---|---|---|---|
| API Server | `src/api/` | Auth, validation, request routing | No |
| Worker | `src/worker/` | Async job execution and retries | No |
| Primary DB | `migrations/` | Durable source of truth | Yes |

## Key Data Flows

### <Primary Flow Name, e.g., Request Ingestion>

1. Client sends authenticated request to `POST /v1/items`.
2. API validates schema, writes record to DB, and enqueues job ID.
3. Worker consumes job, processes payload, and updates status.

## Design Constraints & Trade-Offs

- **Consistency:** <What is strongly vs. eventually consistent and why.>
- **Failure modes:** <What happens when dependency X is unavailable.>
- **Explicit non-goals:** <What this architecture deliberately avoids.>
~~~

## 3. Architecture Decision Record (`docs/adr/NNNN-short-title.md`)

~~~markdown
# ADR-0001: <Decision Title>

- **Status:** Proposed | Accepted | Deprecated | Superseded by ADR-XXXX
- **Date:** YYYY-MM-DD

## Context

<Factual statement of the technical problem, constraints, and forces requiring a decision.>

## Decision

<Exact choice made, stated clearly in active voice.>

## Alternatives Considered

| Option | Pros | Cons / Why Rejected |
|---|---|---|
| Option A (Chosen) | ... | ... |
| Option B | ... | ... |

## Consequences

- **Positive:** <Concrete benefit gained.>
- **Negative / Trade-offs:** <Accepted cost, limitation, or operational burden.>
- **Follow-up:** <Required migration or guardrail, if any.>
~~~

## 4. API / CLI / Config Reference (`docs/reference/<topic>.md`)

~~~markdown
# <Topic> Reference

## Authentication

Include header `Authorization: Bearer <token>`. Tokens expire after `<duration>`.

## `<METHOD> /v1/<resource>`

<One-sentence exact behavior.>

### Parameters

| Name | Location | Type | Required | Description |
|---|---|---|---|---|
| `id` | path | `string` | Yes | Resource UUID |
| `limit` | query | `integer` | No | Max items returned (`1-100`, default `20`) |

### Request Example

```bash
curl -X POST [https://api.example.com/v1/items](https://api.example.com/v1/items) \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"widget"}'
```

### Response (`201 Created`)

```json
{
  "id": "itm_01J...",
  "name": "widget",
  "created_at": "2026-01-15T10:00:00Z"
}
```

### Error Codes

| HTTP Status | Error Code | Cause | Resolution |
|---|---|---|---|
| `400` | `invalid_payload` | Schema validation failed | Inspect `details` field |
| `401` | `unauthorized` | Missing or expired token | Re-authenticate |
| `429` | `rate_limited` | Quota exceeded | Retry after `Retry-After` header |
~~~

## 5. How-To Guide / Operational Runbook (`docs/guides/...` or `docs/runbooks/...`)

~~~markdown
# <Action Verb + Specific Goal>

**When to use:** <Exact trigger condition or symptom.>
**Prerequisites:** <Required permissions, tools, or access.>
**Impact / Risk:** <Downtime, locks, or data impact (especially for runbooks).>

## Steps

1. **<Step title>.** <Exact instruction.>

   ```bash
   <copyable command>
   ```

2. **<Next step>.** <Exact instruction.>

## Verification

Confirm success by checking:

```bash
<verification command>
```

Expected output: `<exact signal of success>`.

## Rollback

If verification fails:

1. <Exact revert command or procedure.>
2. <Post-rollback check.>
~~~

## 6. Troubleshooting (`docs/troubleshooting.md`)

~~~markdown
# Troubleshooting

## <Exact Error Message or Symptom>

- **Symptom:** <What the user observes, including exact error string or exit code.>
- **Cause:** <Root technical reason.>
- **Fix:**

  ```bash
  <exact fix command or config change>
  ```
~~~

## 7. Contributing (`CONTRIBUTING.md`)

~~~markdown
# Contributing

## Local Development Setup

```bash
<clone, install, env prep>
```

## Quality Checks

Run these before opening a pull request (matches CI):

| Check | Command |
|---|---|
| Unit tests | `<cmd>` |
| Integration tests | `<cmd>` |
| Lint & format | `<cmd>` |
| Typecheck / build | `<cmd>` |

## Pull Request Guidelines

- Keep PRs focused on one logical change.
- Add or update tests for behavioral changes.
- Update relevant `docs/` files if public interfaces, config, or architecture change.
~~~