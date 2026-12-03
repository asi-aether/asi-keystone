# Application Integration


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed.**

## Application responsibilities

Applications such as AARAB, GeoAlterSense, and DIOS own their domain workflows,
user-facing interaction, product policy, and application-specific data. This document
does not assert that these systems currently integrate with AION.

## Integration pattern

An application authenticates its users, obtains an authorized engine context through
an approved platform or deployment boundary, requests a declared AION capability, and
handles bounded outcomes. It must not rely on model output as proof of authorization or
correctness. Application data access remains under the application's own policy.

## Contract requirements

Define caller identity, tenant scope, capability, input/output schemas, data
classification, deadlines, idempotency, status/result access, audit, and errors.
Applications should have explicit fallback behavior when AION is unavailable; they
must not imply success when execution was skipped.

