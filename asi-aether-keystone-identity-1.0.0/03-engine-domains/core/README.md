# AION Core


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed.**

AION Core is the foundational engine domain. It composes declared capabilities and
coordinates request-level execution through the domain contracts; it does not own
platform provisioning, user identity, or infrastructure orchestration.

Read the [complete Core specification](specification.md), then the [component
architecture](../../02-architecture/component-architecture.md) and
[engine interfaces](../../05-interfaces/engine-api.md).

