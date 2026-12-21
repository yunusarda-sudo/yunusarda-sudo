# Yunus Arda Güney

Electrical & Electronics Engineering student at İzmir Kâtip Çelebi University (İzmir, Türkiye). I build deterministic agent infrastructure, protocol verification tools, and local-first systems in **Rust**, **Python**, and **TypeScript**, focusing on what holds up outside controlled tests.

[Website](https://yunusardaguney.com) · [Pickable](https://pickable.dev) · [LinkedIn](https://www.linkedin.com/in/yunus-arda-guney/) · [Email](mailto:ardayunusguney@gmail.com)

## Flagship work

### Pickable
[pickable.dev](https://pickable.dev) · [PyPI](https://pypi.org/project/pickable/) · [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.getpickable/pickable) · [getpickable](https://github.com/getpickable)

Deterministic, read-only AI agent-readiness scanner for public websites, APIs, and MCP servers. Ships as a web scanner, a zero-dependency Python CLI and local stdio MCP server (`uvx pickable`), hosted MCP and A2A endpoints, a GitHub Action gate, and client plugins across 12 coding agents.

### [MCP Benchmark](https://github.com/yunusarda-sudo/mcp-benchmark)
Deterministic quantitative quality benchmark and linter for Model Context Protocol (MCP) tool definitions. Checks schemas, estimates token footprint, and reports fixes without requiring an LLM.

### [AegisOS](https://github.com/yunusarda-sudo/arda-suite) (`arda-suite`)
Local-first control plane and shared-memory brain. Unites separate devices and AI agents under one persistent memory over authenticated MCP, with lease-fenced job queues, explicit tool permissions, rootless Podman sandboxes, and a voice-first desktop interface.

### [handoffstone](https://github.com/yunusarda-sudo/handoffstone)
Portable, verifiable, decision-aware context handoffs. AI agents carry decisions, constraints, evidence, and working state across sessions without losing rationale.

## Open source

Merged upstream fixes in Rust and systems tooling:

- [uutils/grep #258](https://github.com/uutils/grep/pull/258): Treat anchors as whole-record delimiters under `-z`.
- [uutils/coreutils #16986](https://github.com/uutils/coreutils/pull/16986): Discard appended bytes after sizing in `split` (`n_chunks_by_line`).
- [uutils/diffutils #420](https://github.com/uutils/diffutils/pull/420): Align unified diff deletion/insertion hunk ordering with GNU diff.
- [uutils/sed #710](https://github.com/uutils/sed/pull/710): Close `addr,~N` range when the skipped target line has passed.
- [Muvon/octomind #177](https://github.com/Muvon/octomind/pull/177): Surface ignored or unknown configuration keys in validate mode.

[Merged upstream pull requests](https://github.com/search?q=author%3Ayunusarda-sudo+is%3Apr+is%3Amerged+-user%3Ayunusarda-sudo&type=pullrequests)

## Products

- [Pickable](https://pickable.dev): Evidence-led AI agent-readiness scanner, CLI, and CI gate.
- [Randevuo](https://randevuo.com.tr/): WhatsApp-first appointment assistant for service businesses.
- [Dava Yermisin?](https://dava-yermisin.netlify.app/): AI-powered Turkish legal risk analysis tool.
- **OPVIA**: Evidence-based opportunity discovery engine and application co-pilot for university students.
- **Saha Günlüğü Pro**: Offline-first field engineering and GPS/Total Station tracking app.
- **Solveny**: Software and AI automation projects.
