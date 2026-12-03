# Compute API


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed; no scheduling endpoint is established.**

## Resource request

A conceptual request contains workload reference, required and preferred resource
capabilities, bounded capacity/memory, maximum duration, caller scope, deadline, and
correlation ID. Do not accept arbitrary host/device identifiers from an untrusted
caller. Authorization and quota apply before discovery or reservation.

## Allocation result

Return an opaque allocation reference, declared resource class/capacity, expiry or
release semantics, health/observation age, and typed status. Avoid leaking infrastructure
inventory. Clearly distinguish reserved, available, and merely observed capacity.

## Release and failure

Release is idempotent where possible. Report reservation expiry, resource unavailable,
quota exceeded, device lost, or uncertain release explicitly. A retry must not create
duplicate reservations.

This is an engine-facing resource abstraction. Global infrastructure provisioning
remains with AETHER or the chosen deployment platform. See [compute specification](../03-engine-domains/compute/specification.md).

