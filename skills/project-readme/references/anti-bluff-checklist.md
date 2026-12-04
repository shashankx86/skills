# Anti-Bluff Writing Rules and Final Audit

Run every drafted README through these rewrites and checks before delivering.

## Banned Bluff Patterns (Before vs. After)

| Bluff (Cut This) | Factual Replacement |
|---|---|
| "A blazing-fast, modern, scalable solution built to empower teams." | "An in-process key-value store written in Rust with LSM-tree persistence." |
| "Easy to use with a clean, intuitive API." | Show a 6-line working code snippet and let the reader judge. |
| "Seamlessly integrates with your favorite tools." | "Exports metrics to Prometheus and reads configuration from JSON or YAML." |
| "Production-ready and battle-tested." | State actual guarantees: "Supports WAL crash recovery and passes Jepsen linearizability checks." (Or omit if unverified.) |
| "Contributions are welcome! Feel free to open a PR!" | "See [CONTRIBUTING.md](CONTRIBUTING.md) for local setup, code style, and PR checks." |

## Formatting and Visual Discipline

- **Badges:** Max 4 badges on a single line directly below the H1 title. Only include badges that convey real status (CI build, package version, license, coverage if real). Skip static vanity badges ("Made with Love", "PRs Welcome").
- **Headings:** Use sentence case or title case consistently. Never put emojis inside `#` headings.
- **Diagrams:** Only add a Mermaid diagram when there are 3+ interacting components or a non-obvious request lifecycle. Keep labels short and avoid hex color hacks that break in GitHub dark mode.
- **Code blocks:** Always specify the syntax language (`bash`, `json`, `python`, `go`, `yaml`, `text`). Do not prefix copyable shell commands with `\$ ` unless showing mixed input and output in the same block.
- **Tables:** Prefer tables over bulleted walls for environment variables, CLI flags, scripts, and workspace packages.

## Final Verification Checklist

- [ ] Sentence 1 explains what the project actually does without marketing adjectives.
- [ ] A developer can identify the stack, prerequisites, and install/run steps in under 30 seconds.
- [ ] Every command, script name, path, port, and env var matches real project facts (or is marked with `<!-- TODO: ... -->`).
- [ ] Quickstart has zero hidden prerequisites (env copy, DB start, migrations, build step are in order).
- [ ] No fabricated benchmarks, user counts, or unshipped features presented as current.
- [ ] Every fenced code block has an explicit language tag.
- [ ] Every Markdown table has aligned headers and concise cells.
- [ ] Total length stays focused (deep docs link out to `docs/` instead of bloating README).