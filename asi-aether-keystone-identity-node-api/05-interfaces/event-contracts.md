# Event Contracts


> **Scope and implementation note:** This is inherited AION architecture/design material, not a description of a running Keystone Identity API feature. The repository contains a PHP HTTP application: `index.php` bootstraps it, `Router/` defines routes, and feature code lives in `Authentication/`, `Admin/`, `User/`, `Finance/`, `Internal/`, `RequestContext/`, `Services/`, `Config/`, `Utils/`, `Exceptions/`, `Bots/`, `Research/`, and `System/`. Treat statements below as proposals unless a matching source file is cited. See `docs/README.md` for the source map.

**Status: Proposed.**

## Envelope

An illustrative event envelope contains `event_id`, `event_type`, `schema_version`,
`occurred_at`, `producer`, `correlation_id`, optional `workload_ref`/`component_ref`,
and a typed `data` payload. IDs and timestamps require documented format and authority.

## Delivery semantics

Before consumers depend on events, specify ordering scope, at-least/at-most-once
delivery, durability, replay, retention, deduplication, and schema evolution. Consumers
must tolerate duplicates and unknown optional fields where the contract permits.
Events should not be treated as an authoritative state store without such guarantees.

## Privacy and security

Authenticate producers, authorize subscriptions, validate schemas, and bound payload
size. Do not include raw prompts, credentials, personal data, or sensitive tool output
by default. Event content is untrusted at the consumer boundary.

## Candidate events

Workload accepted/state changed/terminal, component readiness changed, and resource
allocation outcome are candidate event types only; no event broker is selected.

