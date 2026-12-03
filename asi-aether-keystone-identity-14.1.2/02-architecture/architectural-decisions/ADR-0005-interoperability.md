# ADR-0005: Prefer Model and Technology Interoperability


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

- **Status:** Proposed
- **Date:** 2026-11-30

## Context

Models, serving systems, programming languages, and accelerators evolve at different
rates and vary by deployment.

## Problem

How can AION avoid making an unvalidated vendor or framework a system-wide requirement?

## Decision

Propose stable engine-facing contracts with replaceable adapters. Ollama, vLLM,
external model APIs, NVIDIA GPUs, and other integrations are optional candidates, not
mandatory dependencies or evidence of current support.

## Alternatives considered

- Select one backend as mandatory: simpler initial implementation, greater lock-in.
- Implement every backend up front: broad portability, high unvalidated cost.
- Define adapter boundaries and add integrations against use cases: staged interoperability.

## Consequences

Adapters need capability negotiation, timeouts, error normalization, security review,
and conformance tests. The contract must not erase backend-specific limits.

## Approval

Requires review of the initial adapter contract.

