# Authentication and Authorization

**Status: Source describes authentication mechanisms; this page is not a security review or assurance.**

## User authentication flow

`Authentication/` contains handlers for signup, login, refresh, logout,
verification, password reset, two-factor authentication, and WebAuthn.
`Router/Auth.php` declares routes for these operations. Several route
declarations set `authRequired` to `false`; WebAuthn registration routes set it
to `true`, while login challenge and verification routes set it to `false`.
This flag is route metadata, not a complete security determination.

The global `authMiddleware` in `index.php` handles access-token identification,
applies the route's authentication requirement, checks token/session state, and
contains gateway-trust logic. It also bypasses this middleware for selected
internal node paths, which use the node-registration/authentication flow. The
global CSRF middleware handles mutating requests and has explicit exceptions.
Read the current bootstrap and handler source before relying on any of these
behaviors.

## Node identity

`RequestContext/NodeAuthMiddleware.php` reads Aegis node headers, enforces a
payload-size limit, checks timestamp and nonce shape, requires a hardware
fingerprint, and delegates bootstrap-token or signature verification to the
node registry service. It validates JSON and payload structure before setting
the request identity. This is a description of source paths and branches, not a
claim that the protocol is correctly configured or secure in deployment.

## Authorization and route review

Administrative, user, finance, internal, and webhook handlers are registered
in separate route files. Review route metadata, global middleware, and
controller-level permission checks together. Do not infer access policy only
from route names, folder names, or a route's boolean flag.

## Verification expectations

Before making a security or production claim, review the complete call path,
configuration, backing database behavior, and deployment settings. Test
authentication, authorization, CSRF, token revocation, rate limits, node
signature validation, and error handling with controlled fixtures and an
approved environment. This documentation does not certify those controls.

