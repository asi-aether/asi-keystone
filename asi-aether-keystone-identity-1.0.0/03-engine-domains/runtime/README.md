# AION Runtime


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed.**

AION Runtime defines the bounded execution environment and lifecycle for intelligence
workloads. It is an engine concern, not AETHER's platform control plane.

Read the [complete Runtime specification](specification.md), then
[execution architecture](../../02-architecture/execution-architecture.md) and
[runtime API conventions](../../05-interfaces/runtime-api.md).

