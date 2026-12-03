# HTTP Routes and Interface Notes

**Status: Routes are source-defined; deployed contracts and runtime behavior are unverified.**

The application registers HTTP routes in `Router/*.php` and dispatches them
through `index.php`. The route files group authentication, user, admin,
finance, internal/webhook, and industry-specific operations. Handlers are
referenced by PHP class and method; the route files are the best available
repository-level route catalog.

The route map includes authentication operations such as signup, login,
verification, password reset, two-factor and WebAuthn; authenticated profile,
session, organization and feature operations; administrative controls; finance
operations; and internal node/webhook routes. Consult the corresponding route
file and handler for request validation and behavior. Do not infer request or
response schemas from the route declaration alone.

The other documents in this directory were inherited from AION engine design
material. Engine, inference, compute, and runtime API descriptions are proposals
and are not contracts for this PHP application.

| Document | Scope |
| --- | --- |
| [API standards](api-standards.md) | Source-observed routing conventions and verification cautions |
| [Service contracts](service-contracts.md) | Generic, inherited guidance; not an implemented envelope |
| [Engine API](engine-api.md) | AION design proposal; no corresponding engine contract is established here |
| [Inference API](inference-api.md) | AION design proposal; not an implemented model API |
| [Compute API](compute-api.md) | AION design proposal; not an implemented scheduler API |
| [Runtime API](runtime-api.md) | AION design proposal; not an implemented workload API |
| [Event contracts](event-contracts.md) | Generic design proposal; verify event behavior in source |
| [Versioning](versioning.md) | Generic compatibility guidance, not a release commitment |

