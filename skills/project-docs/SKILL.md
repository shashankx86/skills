---
name: project-docs
description: Design, write, or restructure technical documentation suites for software projects in any tech stack. Use when the user asks to create docs, a docs/ folder, architecture guides, API or CLI references, ADRs, runbooks, onboarding guides, troubleshooting docs, or CONTRIBUTING.md files.
license: MIT
metadata:
  version: "1.0"
  category: documentation
---

# Project Docs

Design and write crisp, zero-fluff technical documentation suites for any software stack, structured so every page has one clear job and stays maintainable as code evolves.

## When to Use

- Designing a `docs/` directory architecture for a new or growing codebase
- Writing architecture overviews, system design docs, or Architecture Decision Records (ADRs)
- Documenting HTTP/RPC APIs, SDK references, CLI specs, schemas, or configuration formats
- Writing operational runbooks, deployment guides, migration guides, or troubleshooting docs
- Creating `CONTRIBUTING.md`, local onboarding guides, or refactoring sprawling docs into clean sections

## Core Framework: Separation by User Intent (Diataxis)

Never mix learning, doing, lookup, and theory in one messy page. Assign every document to exactly one primary mode:

1. **Tutorials (Learning):** Guided end-to-end walkthrough for a newcomer to reach a working result. Minimal theory, guaranteed steps, explicit expected output.
2. **How-To Guides (Task-oriented):** Goal-driven steps for an experienced user solving a specific real-world task (e.g., "Rotate signing keys", "Add a custom storage backend", "Deploy with Docker").
3. **Reference (Information-oriented):** Dry, complete, exact lookup specs (API endpoints, CLI flags, config keys, error codes, DB tables). Mirrors the codebase structure. Zero storytelling.
4. **Explanation (Understanding):** Architecture, data flow, trade-offs, security model, and why decisions were made (including ADRs).

## Workflow

1. **Scope the doc set to actual complexity.** Do not generate 15 empty stub files for a small tool. Match doc count to real maintenance burden:
   - **Small project:** `README.md` + `docs/architecture.md` (optional) + `CONTRIBUTING.md`
   - **Medium app or library:** `docs/README.md` (index), `docs/getting-started.md`, `docs/guides/` (task guides), `docs/reference/` (API/CLI/config), `docs/architecture.md`
   - **Production service / platform:** Add `docs/adr/` (decisions), `docs/runbooks/` (incident & ops procedures), and `docs/troubleshooting.md`
2. **Ground every technical detail in source truth.** Extract endpoints, schemas, error codes, config defaults, and commands from code, OpenAPI/Protobuf/GraphQL specs, migrations, CI files, or explicit user input. Mark missing facts with `<!-- TODO: verify ... -->` instead of fabricating them.
3. **Select templates.** Read [references/doc-templates.md](references/doc-templates.md) for the exact blueprint for each requested document type (Docs Hub, Architecture, ADR, API/CLI Reference, How-To/Runbook, Troubleshooting, Contributing).
4. **Write for fast scanning and execution.** Read [references/style-and-audit.md](references/style-and-audit.md) and apply its precision rules:
   - State prerequisites and scope in the first 3 lines of every guide or runbook
   - Put exact commands, payloads, and expected responses side-by-side
   - Use Markdown tables for parameters, status/error codes, permissions, and comparison matrices
   - Use compact Mermaid diagrams (`flowchart`, `sequenceDiagram`, `erDiagram`) only where spatial or temporal flow beats prose
   - Link between docs using relative paths (`./reference/configuration.md`) and avoid duplicating specs across multiple pages (one source of truth)
5. **Run the final audit.** Verify no mixed Diataxis modes, no filler prose, no orphan pages missing from `docs/README.md`, and no hardcoded secrets or brittle line-number references.

## Stack-Agnostic Rules

- **Prefer auto-generated reference sources:** Point to or build around OpenAPI/Swagger, Protobuf, GraphQL SDL, JSDoc/TSDoc, Rustdoc, Sphinx, or Go doc comments rather than hand-copying hundreds of internal functions into Markdown.
- **Keep diagrams text-based:** Use Mermaid in Markdown so diffs review cleanly in Git and render in both light and dark themes.
- **Avoid brittle code mirrors:** Never reference exact line numbers (`src/auth.ts:142`) that rot on the next commit. Reference symbol names and file paths (`verifyToken` in `src/auth/token.ts`).

## Common Pitfalls

- **Paraphrasing code line by line:** Explain boundaries, invariants, data flow, and why a design exists; let code explain syntax.
- **Duplicating the same config table across files:** Define config/env specs once in `docs/reference/configuration.md` and link to it from guides and README.
- **Runbooks without verification or rollback:** Every operational procedure must state how to verify success and how to roll back if it fails.
- **Orphan documentation:** Every file under `docs/` must be linked from `docs/README.md` (or the root `README.md`) with a one-line description.