# Integration


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed; no ecosystem integration is implemented by these documents.**

| Integration | Purpose |
| --- | --- |
| [AETHER](aether-integration.md) | Define complementary platform/engine responsibilities and conceptual contracts |
| [AARAB](aarab-integration.md) | Describe a possible specialized-application integration boundary |
| [Applications](application-integration.md) | Define how specialized systems consume engine capabilities |
| [External systems](external-system-integration.md) | Define adapter and trust boundaries for models, accelerators, and services |

Every integration requires an owner, trust model, data classification, contract version,
failure behavior, and evidence. Do not invent endpoint URLs or imply connectivity.

