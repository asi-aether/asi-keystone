# Auditability


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed.**

## Audit events

Record security-relevant actions: authentication/authorization decisions, capability
invocation, model/provider selection where permitted, tool approval and execution,
resource allocation, workload cancellation, configuration changes, and administrative
access. Include actor/service, action, resource reference, outcome, timestamp,
correlation ID, and policy/approval reference when available.

## Integrity and access

Audit records should be access-controlled, tamper-evident according to deployment
requirements, time-synchronized, and retained only under an approved policy. Define
export, deletion, and incident preservation behavior. No particular audit storage or
immutability mechanism is selected.

## Data minimization

Do not capture full prompts, model output, credentials, personal data, or tool payloads
by default. Use opaque references and normalized outcomes. Restrict any exceptional
content capture by purpose, consent/legal basis, access, and retention.

## Validation

Future tests should verify that denied actions and sensitive operations produce
appropriate records, while redaction prevents secrets and tenant data from appearing.
Audit failure behavior must be explicit; high-risk execution may need to fail closed
when required auditing is unavailable.

