# Keystone Identity Node API Documentation

This documentation is being aligned with the PHP application in
`asi-aether-keystone-identity-node-api/`. The source identifies the module in
its PHP headers as the **ASI Authenticate Node API**; this documentation uses
the repository's Keystone Identity name and does not infer a production
deployment or a final product naming decision.

The configured production hostname is
`https://aether-keystone-identity.arybit.co.ke`. This target does not verify
deployment or reachability.

## Implementation status and scope

This repository contains an implemented PHP HTTP application. Its entry point
is [`../index.php`](../index.php), route definitions are in `../Router/`, and
Apache rewrite and response-header rules are in [`../.htaccess`](../.htaccess).
The implementation provides authentication, user and admin operations,
finance, node registration and internal APIs, research endpoints, and service
integrations. Code presence describes the repository only; it does not prove
that a route is reachable, correctly configured, secure, or deployed.

The remainder of this documentation tree includes inherited AION engine design
material. Those engine-domain, inference, compute, and runtime proposals are
not descriptions of this PHP application's implementation. They are marked in
the individual documents and must not be used as API or deployment contracts.

## Source map

| Source path | Responsibilities visible in the repository |
| --- | --- |
| `../index.php` | Bootstrap, autoloading, configuration, dependency setup, route loading, and request middleware |
| `../Router/` | Route registration for authentication, user, admin, finance, internal/webhook, and industry-specific operations |
| `../Authentication/` | Signup, login, refresh, logout, verification, password reset, two-factor, and WebAuthn handlers |
| `../Admin/` | Administrative user, finance, organization, system, platform, compliance, moderation, and support handlers |
| `../User/` | User account, profile, sessions, notifications, finance-related and industry-specific controllers |
| `../Finance/` | Transaction, billing, deposit, withdrawal, and payment webhook handlers |
| `../Internal/` | Internal API handlers, including node operations |
| `../RequestContext/` | Request identity types and Aegis node-authentication middleware |
| `../Services/` | Application services and external-service integration components |
| `../Config/` | Environment-backed application configuration and defaults |
| `../Utils/` and `../Exceptions/` | Shared HTTP, client, validation, resolution, and error utilities |
| `../Bots/`, `../Research/`, `../System/` | Bot, research, and health/system behavior |

The route files register handlers; the request bootstrap and middleware determine
how those routes are loaded and processed. Consult the corresponding source
before relying on a method, route, authentication property, or integration.

## Documentation map

| Area | How to interpret it for this repository |
| --- | --- |
| [Foundation](01-foundation/identity.md) | Repository identity and documentation status; distinguish product naming from PHP headers |
| [Architecture](02-architecture/system-architecture.md) | Inherited conceptual AION material, not the current application topology |
| [Engine domains](03-engine-domains/README.md) | AION proposals with no direct implementation mapping in this PHP application |
| [Intelligence](04-intelligence/README.md) | Conceptual AION material; not a claim about implemented model or reasoning services |
| [Interfaces](05-interfaces/README.md) | Contract guidance only; inspect `../Router/` and handlers for source-defined behavior |
| [Integration](06-integration/README.md) | Integration proposals; configured clients in source do not establish live connectivity |
| [Security](07-security/README.md) | Security design material, not a security assessment or assurance |
| [Operations](08-operations/README.md) | Operational guidance; no deployment or production health is established by this repository |
| [Engineering](09-engineering/README.md) | Documentation guidance; verify code, tooling, and tests in the repository |
| [Roadmap](10-roadmap/README.md) | Inherited AION planning material, not a delivery schedule for this API |
| [Glossary](glossary/README.md) | Terms used within the inherited design documents |

## Route and runtime notes

`index.php` builds the router and loads PHP route-definition files from `Router/`
(or a nested `Auth/Router/` directory when present). The root health route is
registered in the bootstrap. The route catalog is therefore source-defined;
it is not a substitute for testing the running service.

The `.htaccess` rules forward non-file and non-directory paths to `index.php`
and pass the Authorization header to PHP. They also declare response headers.
The effective behavior depends on the web-server configuration and must be
verified in the deployment environment.

## Safe documentation practice

Do not publish secrets, log contents, private user data, or unverified production
URLs. Treat environment-variable defaults as configuration hints, not credentials
or evidence that external services are available. Record a route or capability
as implemented only when linked to source; record tests and deployment status
separately with the exact evidence and environment.
