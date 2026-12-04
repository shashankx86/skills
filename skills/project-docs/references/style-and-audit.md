# Technical Style Guide and Documentation Audit

Apply these rules across every documentation file to keep writing crisp, accurate, and durable.

## Precision Writing Rules

- **Lead with the answer or action.** Open every page with 1-2 sentences defining scope ("This guide explains how to configure TLS termination for the HTTP gateway."). Cut history lessons and throat-clearing intros ("In today's fast-paced cloud environments...").
- **Use active voice and second person.** Write "Run `make migrate` to apply pending migrations" instead of "Pending migrations can be applied by running `make migrate`."
- **One concept per term.** Pick one canonical name for each domain entity (do not rotate between "workspace", "org", "tenant", and "account" for the same object).
- **Show real shapes, not vague prose.** A 6-line JSON payload or 4-row table communicates faster and more accurately than two paragraphs describing fields.
- **Explicit placeholders.** Use consistent angle-bracket or ALL_CAPS placeholders (`<API_KEY>`, `<PROJECT_ID>`) and never mix fake credentials that trip secret scanners.
- **State defaults and units.** Always include units (`timeout_ms`, `max_bytes`, `ttl_seconds`) and exact default values in config tables.

## Diagram Rules (Mermaid)

- Use `flowchart LR` or `flowchart TD` for system architecture and pipelines.
- Use `sequenceDiagram` for multi-party auth, webhooks, or distributed transactions.
- Use `erDiagram` for core database entity relationships (limit to key entities, not 40 join tables).
- Cap diagrams at roughly 8-12 nodes. If larger, split into a high-level overview plus focused subsystem diagrams.
- Avoid custom hex color styling (`style A fill:#...`) that breaks readability in dark or light mode.

## Maintenance & Freshness Rules

- **Single source of truth:** Define each spec (env vars, error codes, CLI flags) in one Reference file and link to it everywhere else.
- **No brittle references:** Link to file paths and symbol names (`SessionStore` in `internal/session/store.go`), never line numbers.
- **Separate stable facts from volatile numbers:** Do not hardcode counts that rot quickly ("Supports 47 integrations", "Currently has 12 tables") unless generated automatically.

## Final Documentation Audit

- [ ] Every page fits one clear Diataxis mode (Tutorial, How-To, Reference, or Explanation).
- [ ] Every doc opens with scope/prerequisites within the first 3 lines.
- [ ] Zero marketing filler, vague claims, or unverified commands.
- [ ] All code blocks specify a language tag and are directly copy-pasteable.
- [ ] Every config, flag, parameter, or error spec uses a structured table with types/defaults.
- [ ] Every operational runbook or migration guide includes Verification and Rollback sections.
- [ ] Every file in `docs/` is linked from `docs/README.md` with relative paths that resolve cleanly.
- [ ] Missing or unverified project details are explicitly marked with `<!-- TODO: ... -->`.