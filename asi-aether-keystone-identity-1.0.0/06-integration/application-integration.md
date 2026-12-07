# Application Integration


> **Scope and implementation note:** The general AION architecture/design sections below remain proposals unless a matching source file is cited. The Strata subsection describes a source-implemented Keystone route; this does not verify deployment or live connectivity. The repository contains a PHP HTTP application bootstrapped by `index.php`, with routes in `Router/` and feature code in the application modules. See `docs/README.md` for the source map.

**Status:** General integration pattern proposed; Keystone Strata proxy implemented in source.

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

## Aether AION Strata mission operations

Keystone exposes the authenticated `POST /users/me/strata/missions` route for
the owner-scoped Strata mission actions `get`, `list`, `count`, `create`,
`update`, and `delete`. It validates the caller through Keystone's existing
authentication middleware, validates the action and bounded JSON request, and
forwards the bearer token to `${AION_STRATA_API_URL}/api/v1/missions` over
verified HTTPS. The default upstream origin is
`https://aether-aion-strata-engine.arybit.co.ke`; operators may override it
with the server-side `AION_STRATA_API_URL` setting.

The Strata API independently validates the forwarded token through this
service's authenticated `GET /users/me` endpoint and derives mission ownership
from the returned identity. Keystone does not expose Strata's administrative
SQL, export, or database-session operations and does not access the Strata
schema directly. No production deployment or live connectivity is implied by
this source configuration.

## Signal Messaging email delivery

Keystone's `MailClient` sends transactional email to Signal Messaging at
`https://aether-signal-messaging.arybit.co.ke` by default, using the configured
`MAIL_ENDPOINT_URL` and verified HTTPS. Requests include a service bearer token
from Keystone's `SIGNAL_MESSAGING_API_TOKEN`; configure the same random
32-character-or-longer token in Signal Messaging's runtime environment. Keep
both copies in server-side secret storage, never in browser configuration.

Keystone continues to supply its configured SMTP connection details in the
server-to-server request body; Signal Messaging uses them to deliver the
message. The checked-in Signal API currently implements email delivery, not
SMS. Deployment and live delivery have not been verified.

