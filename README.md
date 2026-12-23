# Hi, I'm Chen

Independent developer/researcher working on reliability for long-horizon, multi-agent coding systems.

My current focus is **context correctness**: verifying that coding agents still obey original constraints after context compression, session recovery, tool use, code changes, and handoff to another agent. Existing memory systems optimize recall; observability tools record what happened. I study whether the agent's working state is still true.

### Current work

- **Context-correctness verification layer** — structured state ledger, pre/post-compaction constraint diffing, evidence binding to files/commits/tests, stale-memory invalidation, cross-tool handoff auditing, cache/cost analysis.
- **Multi-agent observability prototype** — local desktop interface for inspecting agent activity and status in a read-only way, without exposing secrets or inventing usage data.
- **Fault-injection baseline** — 20 tasks, 45 constraints, 39 injected state-drift faults; a simple ledger verifier detected 35/39 faults (precision 0.946, recall 0.897). This is a sanity-check baseline, not a model benchmark or production result: https://github.com/cxisdawn/context-correctness-baseline

### Interests

- Long-horizon coding agents and agent harnesses
- MCP / hooks / tool-use reliability
- Evaluation design and failure taxonomy
- Local-first developer tools
- Multilingual AI workflows (Chinese / Japanese / English)

### Collaboration

I am looking for research or industry partners interested in controlled evaluations of agent reliability, especially teams using Codex, GitHub Copilot, Claude Code, or heterogeneous multi-agent workflows.
