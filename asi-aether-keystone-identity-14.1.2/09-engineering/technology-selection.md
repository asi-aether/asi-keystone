# Technology Selection


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed criteria; no stack is selected.**

## Candidate technologies

Python, Java, PHP, JavaScript, and TypeScript may suit different components. FastAPI,
MySQL, PostgreSQL, Redis, Qdrant, MinIO, Ollama, vLLM, Docker, Kubernetes, and other
systems are examples for evaluation, not mandatory dependencies or verified integrations.

## Selection criteria

Evaluate component fit, maintainability, security support, performance, interoperability,
ecosystem maturity, licensing, team capability, deployment constraints, portability,
observability, operational burden, and total cost. Prefer the smallest dependable set
that meets measured requirements.

## Decision process

For material choices, record use case, alternatives, constraints, security/data impact,
operational ownership, benchmark or prototype evidence, migration path, and exit strategy
in an ADR. Avoid selecting a database, framework, or queue before persistence, latency,
consistency, and deployment requirements are known.

