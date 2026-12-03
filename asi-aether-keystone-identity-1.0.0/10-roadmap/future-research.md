# Future Research


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed research questions, not committed features.**

- What workload classes and evaluation sets represent actual AION use cases?
- What data classifications, tenant boundaries, and residency constraints apply?
- Which model-serving adapters provide needed capability without unacceptable lock-in?
- What hardware discovery and allocation are feasible across heterogeneous systems?
- Which workloads require distribution, and what consistency/partial-failure semantics?
- What isolation level is necessary for model, adapter, and tool execution?
- What measurable latency, throughput, and cost targets matter to users?
- Which intelligence evaluations can detect regressions, misuse, and brittle behavior?

Research should produce evidence and trade-offs, not an assumed technology commitment.

