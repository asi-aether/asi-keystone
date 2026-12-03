# AION Inference


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed.**

AION Inference defines the engine-facing boundary for model metadata, adapters, and
inference execution. It does not mandate a model vendor or serving framework.

Read the [complete Inference specification](specification.md), plus
[model integration](../../04-intelligence/model-integration.md) and
[inference API conventions](../../05-interfaces/inference-api.md).

