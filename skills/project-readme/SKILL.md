---
name: project-readme
description: Write, rewrite, or audit clear, zero-fluff README.md files for software projects in any tech stack. Use when the user asks to create or overhaul a README, repository landing page, GitHub project overview, quickstart section, or open-source repo intro.
license: MIT
metadata:
  version: "1.0"
  category: documentation
---

# Project README

Write factual, scannable, well-structured `README.md` files for any language, framework, or infrastructure stack without marketing hype or filler.

## When to Use

- Creating a new `README.md` for an application, library, CLI, monorepo, data pipeline, or infrastructure repo
- Rewriting a bloated, vague, or outdated README into a clean engineering landing page
- Auditing an existing README for missing setup steps, dead claims, or poor visual hierarchy
- Drafting a quickstart or repository overview from source code, manifests, or user notes

## Core Principles

- **Zero bluff:** State what the project does, how it works, and its real constraints. Cut hype adjectives ("blazing-fast", "revolutionary", "seamless", "next-generation", "powerful").
- **Verify before writing:** Ground every command, file path, flag, port, and environment variable in actual repository files or explicit user input. Never invent scripts, metrics, benchmarks, or features.
- **Flag gaps honestly:** If required facts are missing (license, exact runtime version, required env vars), insert an explicit `<!-- TODO: ... -->` placeholder or ask briefly instead of guessing.
- **Show before explaining:** Put a 1-2 sentence definition and a working usage or quickstart block near the top so a developer evaluates the project in under 30 seconds.
- **Visual restraint:** Use clean tables, fenced code blocks with language tags, and at most one concise Mermaid diagram if architecture needs clarification. Avoid badge clutter, emoji-decorated headings, and ASCII banners.

## Workflow

1. **Inspect project facts.** Identify the project archetype (library/SDK, CLI tool, web app/API service, monorepo, data/ML pipeline, or IaC/ops repo) and extract verified setup facts from manifests, lockfiles, Dockerfiles, CI workflows, or user input. Read [references/templates.md](references/templates.md) for the stack-detection matrix and archetype blueprints.
2. **Choose the leanest structure.** Only include sections that earn their space. A small CLI does not need a Roadmap or Architecture section; a distributed backend service does.
3. **Write the top fold first.** Include:
   - H1 project title
   - One-sentence summary naming the problem solved and core mechanism
   - Optional status badges (max 3-4 high-signal badges: CI build, package version, license, runtime)
   - One concrete visual or snippet (minimal working code example, terminal output, or concise diagram)
4. **Build core sections in reading order:**
   - **Scope / Non-goals (optional, 3-5 bullets):** Key capabilities and explicit constraints or trade-offs
   - **Prerequisites:** Exact runtime/tool versions only (e.g., Go 1.22+, PostgreSQL 16)
   - **Quickstart / Installation:** Copy-pasteable commands from clone or install to first verified output
   - **Usage:** Real examples covering the 80% use case before edge cases
   - **Configuration:** Markdown table of env vars or config keys (`Name`, `Required`, `Default`, `Description`)
   - **Development & Testing:** Exact commands for tests, linters, typechecks, and local builds
   - **Project Layout or Architecture (only if non-obvious):** Compact 1-2 level directory summary or simple Mermaid flowchart
   - **Contributing & License:** Pointer to `CONTRIBUTING.md`, `docs/`, and exact license name
5. **Run the anti-bluff audit.** Read [references/anti-bluff-checklist.md](references/anti-bluff-checklist.md) and pass every check before finalizing. Strip filler transitions, verify every code block has a language identifier, and confirm Quickstart runs top-to-bottom with no hidden prerequisites.

## Stack-Agnostic Rules

- **Match real tooling:** Never assume `npm` if `pnpm-lock.yaml` or `bun.lock` exists; never assume `pip` if `uv.lock` or `poetry.lock` exists; honor `Makefile`, `justfile`, `Taskfile.yml`, or `flake.nix` when present.
- **Separate install from dev setup:** Library and CLI users want package manager install (`cargo add`, `pip install`, `go get`, `npm i`); contributors want clone-and-test steps near the bottom.
- **Keep README as the front door:** Once a README exceeds roughly 250-350 lines or covers deep architecture, full API references, or ops runbooks, summarize briefly and link out to `docs/`.

## Common Pitfalls

- **Listing planned features as shipped:** Keep unbuilt ideas out of the main feature list; omit roadmaps unless explicitly requested.
- **Unexplained file trees:** Never dump a 40-line `tree` output. Only list top-level directories with a one-line purpose for each.
- **Broken quickstarts:** Commands that fail without an undocumented `.env` copy step or database migration destroy trust. Always include the exact prep step (e.g., `cp .env.example .env`).
- **Over-formatting:** Avoid center-aligned HTML `<div align="center">` walls, nested callouts, and emojis on every bullet. Use standard GitHub Flavored Markdown.