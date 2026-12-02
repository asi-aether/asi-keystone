# Operations


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed operational requirements; no deployment model is implemented or supported.**

Operational controls apply to future AION deployments and must be designed with the
chosen environment and AETHER integration.

| Topic | Document |
| --- | --- |
| Logs, metrics, and traces | [Observability](observability.md) |
| Deployment boundaries | [Deployment models](deployment-models.md) |
| Recovery and failure handling | [Resilience and recovery](resilience-and-recovery.md) |

