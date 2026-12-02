# Observability


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed.**

## Signals

Candidate engine signals include request/admission count, workload state and duration,
queue wait, inference latency, adapter error category, resource allocation, cancellation,
and component readiness. AETHER may correlate platform-wide service and orchestration
signals; AION owns its engine-level telemetry contract.

## Logging

Use structured logs with timestamp, severity, component, correlation/workload reference,
and normalized error code. Do not log prompts, raw model output, credentials, sensitive
tool arguments, or full tenant identifiers by default. Redact at source; restrict access
and retention.

## Metrics

Use bounded-cardinality labels. Never label metrics with prompts, user IDs, arbitrary
model inputs, or unbounded workload IDs. Define units, aggregation windows, and
collection failure behavior before publishing dashboards or service-level claims.

## Tracing

Propagate correlation/trace context across approved boundaries, with sampling and
tenant-aware access controls. Avoid baggage containing secrets or sensitive data.
External adapters may not preserve trace context; document this limitation.

## Health

Separate liveness from readiness. Readiness should reflect required capabilities and
dependency degradation without leaking private topology. Health endpoints, if added,
must be authenticated or otherwise protected where their details are sensitive.

