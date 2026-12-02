# AION Compute


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed.**

AION Compute defines the engine-side abstraction for describing resources and
coordinating bounded resource requests. It does not claim that specific hardware is
deployed or replace AETHER's infrastructure provisioning.

Read the [complete Compute specification](specification.md), then [resource and
workload standards](../../05-interfaces/compute-api.md) and
[deployment models](../../08-operations/deployment-models.md).

