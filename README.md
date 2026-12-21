# Yunus Arda Güney

Electrical & Electronics Engineering student at İzmir Kâtip Çelebi University (İzmir, Türkiye). I build deterministic agent infrastructure, protocol verification tools, and local-first systems in **Rust**, **Python**, and **TypeScript**, focusing on what holds up outside controlled tests.

[Website](https://yunusardaguney.com) · [Pickable](https://pickable.dev) · [LinkedIn](https://www.linkedin.com/in/yunus-arda-guney/) · [Email](mailto:ardayunusguney@gmail.com)

## Flagship work

### Pickable
[pickable.dev](https://pickable.dev) · [PyPI](https://pypi.org/project/pickable/) · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.getpickable/pickable) · [getpickable](https://github.com/getpickable)

Deterministic, read-only AI agent-readiness scanner for public websites, APIs, and MCP servers. Ships as a web scanner, a zero-dependency Python CLI and local stdio MCP server (`uvx pickable`), hosted MCP and A2A endpoints, a GitHub Action gate, and client plugins across 12 coding agents.

### [MCP Benchmark](https://github.com/yunusarda-sudo/mcp-benchmark)
Deterministic, zero-LLM quality benchmark for Model Context Protocol (MCP) tool definitions. Includes a schema and security linter, an auto-fixer, and a CI gate (CLI, TypeScript/JS API, GitHub Action with SARIF output), plus a leaderboard synced from the MCP registry.

### [ARDA Suite](https://github.com/yunusarda-sudo/arda-suite)
Local-first agent stack in three parts:
- `apps/jarvis`: macOS voice assistant and headless Linux/Raspberry Pi daemon.
- `apps/jarvis/arda`: bounded agent execution runtime with an AUTO/CONFIRM/DENY tool permission policy, lease-fenced Git CAS acceptance, and rootless Podman sandboxes.
- `services/memory`: standalone mem0 + Qdrant + Ollama shared memory service, served over stdio and loopback bearer-authenticated HTTP MCP.

### [handoffstone](https://github.com/yunusarda-sudo/handoffstone)
Stdlib-only Python library and local stdio MCP server (`handoffstone-mcp`) for portable, schema-checked, decision-aware agent context handoffs. Tracks supersession history and evidence locators, fits handoffs to a token budget, and fails closed on secret and scope violations.

## Open source

Merged upstream fixes in Rust and systems tooling:

- [uutils/grep #258](https://github.com/uutils/grep/pull/258): Treat anchors as whole-record delimiters under `-z`.
- [uutils/coreutils #16986](https://github.com/uutils/coreutils/pull/16986): Discard appended bytes after sizing in `split` (`n_chunks_by_line`).
- [uutils/diffutils #420](https://github.com/uutils/diffutils/pull/420): Align unified diff deletion/insertion hunk ordering with GNU diff.
- [uutils/sed #710](https://github.com/uutils/sed/pull/710): Close `addr,~N` range when the skipped target line has passed.
- [Muvon/octomind #177](https://github.com/Muvon/octomind/pull/177): Surface ignored or unknown configuration keys in validate mode.

[Merged upstream pull requests](https://github.com/search?q=author%3Ayunusarda-sudo+is%3Apr+is%3Amerged+-user%3Ayunusarda-sudo&type=pullrequests)

## Products

- [Pickable](https://pickable.dev): Deterministic AI agent-readiness scanner, CLI, and CI gate.
