# Yunus Arda Güney

I build developer tools, AI agents, and the systems around them — mostly in **Rust**, **Python**, and **TypeScript**, with a focus on what happens when a demo has to work reliably.

I'm an Electrical & Electronics Engineering student at İzmir Kâtip Çelebi University. Based in İzmir, Türkiye, I work across software, hardware, and early-stage products.

[Website](https://yunusardaguney.com) · [LinkedIn](https://www.linkedin.com/in/yunus-arda-guney/) · [Email](mailto:ardayunusguney@gmail.com)

## Selected work

### [MCP Benchmark](https://github.com/yunusarda-sudo/mcp-benchmark)
A deterministic linter and quality benchmark for MCP tool definitions. It checks schemas, estimates token footprint, and suggests fixes without requiring an LLM.

### [AegisOS](https://github.com/yunusarda-sudo/arda-suite)
A distributed, local-first control plane and shared-memory brain that unites separate devices and AI agents under one persistent memory over authenticated MCP — enabling cross-device task delegation with lease-fenced job queues, explicit tool permissions, rootless Podman sandboxes, and a voice-first desktop interface.

### [handoffstone](https://github.com/yunusarda-sudo/handoffstone)
A lightweight way to carry decisions, constraints, evidence, and working state between AI agents without losing the reasoning behind them.

## Open source, beyond my own repos

I contribute fixes to developer tools, POSIX utilities, and agent infrastructure. A few merged and verified examples:

- [uutils/grep #258](https://github.com/uutils/grep/pull/258) — Treat anchors as whole-record delimiters under `-z`.
- [uutils/coreutils #16986](https://github.com/uutils/coreutils/pull/16986) — Discard appended bytes after sizing in `split` (`n_chunks_by_line`).
- [uutils/diffutils #420](https://github.com/uutils/diffutils/pull/420) — Align unified diff deletion/insertion hunk ordering with GNU diff.
- [uutils/sed #710](https://github.com/uutils/sed/pull/710) — Close `addr,~N` range when the skipped target line has passed.
- [Muvon/octomind #177](https://github.com/Muvon/octomind/pull/177) — Surface ignored or unknown configuration keys in validate mode.

[See my merged upstream pull requests](https://github.com/search?q=author%3Ayunusarda-sudo+is%3Apr+is%3Amerged+-user%3Ayunusarda-sudo&type=pullrequests)

## Products

- [Randevuo](https://randevuo.com.tr/) — A WhatsApp-first appointment assistant for service businesses.
- [Pickable](https://pickable.yunusardaguney.com) — Evidence-led website readiness and growth reporting for people and AI agents.
- [Dava Yermisin?](https://dava-yermisin.netlify.app/) — AI-powered Turkish legal risk analysis tool.
- **OPVIA** — Evidence-based opportunity discovery engine and application co-pilot for university students.
- **Saha Günlüğü Pro** — Offline-first field engineering & GPS/Total Station tracking app.
- **Solveny** — Software and AI automation projects.

---

I care about useful tools, clear interfaces, and understanding why systems fail.
