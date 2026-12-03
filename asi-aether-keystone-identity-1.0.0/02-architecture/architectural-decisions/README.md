# Architectural Decision Records


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

ADRs capture consequential choices and their status. A proposed ADR is a question for
review, not an approved policy.

## Process

1. Copy the ADR template if one is added to this repository; no template file is
   currently present in this checkout.
2. Use the next available four-digit number and a short kebab-case title.
3. Record context, problem, options, decision, consequences, status, date, and reviewers.
4. Set status to `Proposed` until an authorized maintainer accepts it.
5. When superseded, preserve the old record and link the replacement.
6. Update relevant specifications and this index after a decision.

## Current records

| ADR | Topic | Status |
| --- | --- | --- |
| [ADR-0001](ADR-0001-aion-engine-family.md) | AION as an independent engine family | Proposed |
| [ADR-0002](ADR-0002-aion-aether-boundary.md) | AION/AETHER responsibility separation | Proposed |
| [ADR-0003](ADR-0003-documentation-first.md) | Documentation-first development | Proposed |
| [ADR-0004](ADR-0004-modular-engine-domains.md) | Four modular engine domains | Proposed |
| [ADR-0005](ADR-0005-interoperability.md) | Model and technology interoperability | Proposed |
| [ADR-0006](ADR-0006-deployment-models.md) | Standalone and integrated deployment | Proposed |

