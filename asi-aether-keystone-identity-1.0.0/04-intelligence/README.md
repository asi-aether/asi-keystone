# Intelligence Architecture


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed; no intelligence capability is implied to be implemented.**

These documents describe capabilities that may be composed by AION and by external
systems. AION owns engine-facing execution contracts; AETHER may provide platform
identity, agent infrastructure, knowledge infrastructure, and governance; applications
own domain policy, user experience, and business-specific workflows.

| Topic | Document |
| --- | --- |
| Models and adapters | [Model integration](model-integration.md) |
| Reasoning and orchestration boundaries | [Reasoning architecture](reasoning-architecture.md) |
| Modalities | [Multimodal architecture](multimodal-architecture.md) |
| Context and retrieval | [Context management](context-management.md) |
| Persistent memory | [Memory integration](memory-integration.md) |
| External tools | [Tool execution](tool-execution.md) |
| Workload classes | [Intelligence workloads](intelligence-workloads.md) |

