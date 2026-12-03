# ADR-0001: Establish AION as an Independent Intelligence Engine Family


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

- **Status:** Proposed
- **Date:** 2026-11-30

## Context

Arybit Super Intelligence includes both platform infrastructure and engine-level
capabilities. AION needs a distinct technical identity and evolution path.

## Problem

Without a clear engine boundary, platform responsibilities, model execution, and
application behavior can become coupled and ownership unclear.

## Decision

Propose AION as an independently specified intelligence-engine family within Arybit
Super Intelligence, responsible for engine capabilities and computational execution.
This ADR does not authorize a separate deployment, legal entity, or implementation.

## Alternatives considered

- Treat AION as a feature within AETHER: simpler naming, but obscures engine ownership.
- Place all capabilities in each application: avoids a shared engine, but duplicates
  contracts and execution concerns.
- Separate engine family: clearer responsibilities, with integration and governance
  costs.

## Consequences

Specifications must define stable boundaries and avoid assuming AION is a running
service. Independent evolution requires compatibility and integration governance.

## Approval

Requires review and acceptance by authorized Arybit maintainers.

