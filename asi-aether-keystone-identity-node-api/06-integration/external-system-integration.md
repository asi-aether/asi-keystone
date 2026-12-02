# External System Integration


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed.**

## Adapter boundary

External models, model-serving frameworks, accelerators, storage, and telemetry systems
are reached through narrow adapters with explicit capability declarations, versions,
authentication, data-egress policy, timeouts, and error mapping.

## Model-serving systems

Ollama, vLLM, and hosted model APIs are possible examples, not mandatory dependencies,
verified integrations, or an endorsement. Each candidate requires protocol/version
review, credential handling, capability tests, rate/size limits, privacy and retention
review, and failure semantics.

## Compute systems

NVIDIA GPUs and future heterogeneous accelerators are possible resource classes. Do
not assume installed devices, drivers, runtime compatibility, or provider access.
Hardware adapters must define discovery freshness, capacity, memory, isolation, telemetry,
device-loss behavior, and cleanup.

## Network and supply chain

Use explicit egress allowlists and TLS verification. Prevent SSRF through untrusted
URLs; do not permit arbitrary client-selected backend addresses. Pin and verify
dependencies and model artifacts according to a future supply-chain policy. Never
log external credentials or full sensitive payloads.

