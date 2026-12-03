# HTTP API: Source-Observed Conventions

**Status: Descriptive of repository code only; this is not a contract or security assessment.**

## Routing and dispatch

`index.php` constructs the router, adds middleware, and loads route-definition
files from `Router/` (or `Auth/Router/` when that nested directory exists).
Routes are registered with HTTP method, path, handler class/method, and an
`authRequired` flag. The router supports GET, POST, PUT, PATCH, DELETE, route
groups, and path parameters. `Router/*.php` is the authoritative source for
registered paths in this checkout.

The route flag is only one part of request processing: global middleware also
runs. Inspect the bootstrap and handler before describing a route as public,
authenticated, or operational. Route presence does not verify that its handler
resolves or that its backing services are available.

## Request and response behavior

The bootstrap and shared utilities implement request parsing and response
handling. Individual controllers and handlers define endpoint-specific fields
and status behavior. This documentation does not define a universal JSON
envelope, pagination scheme, idempotency policy, or compatibility guarantee.
Use handler and utility source when documenting an individual endpoint.

## Authentication and state-changing requests

The bootstrap registers CORS, logging, rate-limit, node-registration,
authentication, maintenance-mode, and CSRF middleware. Exact behavior depends
on their implementation and order in `index.php`. Do not treat route metadata
or a request header alone as proof of authorization.

## External service boundaries

`index.php`, `Config/Config.php`, and `Services/` contain configuration and
client setup for external services. A configured URL or client does not prove
that a remote service is reachable or that its payload contract is compatible.
Verify integrations in the matching client, handler, tests, and target
environment before documenting them as supported.

## Change and verification

When documenting or changing an endpoint:

1. Link the route declaration and handler implementation.
2. Record request validation, response behavior, and auth/middleware behavior
   from source rather than inferring them from names.
3. Keep unverified deployment URLs and credentials out of documentation.
4. Report test evidence with the exact check and environment; do not equate
   syntax validation with API compatibility or production readiness.

