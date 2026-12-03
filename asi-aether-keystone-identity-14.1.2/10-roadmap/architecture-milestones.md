# Architecture Milestones


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed.**

## Foundation

- Confirm product identity, repository scope, and status vocabulary.
- Review system boundary and AION/AETHER responsibilities.
- Establish ADR ownership and approval authority.
- Review documentation and security reporting process.

## Specification readiness

- Review all four domain specifications with implementation stakeholders.
- Resolve workload identity, tenant scope, deadlines, cancellation, and error semantics.
- Define initial model/compute adapter capability contracts.
- Establish data classification and minimum standalone security controls.

## Exit criteria

Move from foundation to implementation planning only when owners, accepted boundaries,
testable contracts, security assumptions, and an implementation repository strategy
are documented. No dates are implied.

