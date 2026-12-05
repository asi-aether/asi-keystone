# Development Status

**Repository status: PHP application source is present. Runtime and deployment status are unverified.**

The configured production hostname is
`https://aether-keystone-identity.arybit.co.ke`; this does not establish a live
deployment or production reachability.

## Evidence in this repository

The application entry point is [`../../index.php`](../../index.php). PHP code
exists under `Admin/`, `Authentication/`, `Bots/`, `Config/`, `Exceptions/`,
`Finance/`, `Internal/`, `RequestContext/`, `Research/`, `Router/`, `Services/`,
`System/`, `User/`, and `Utils/`. Apache rewrite rules are in
[`../../.htaccess`](../../.htaccess).

These files are evidence of source code, not proof that the application builds
or runs successfully, that every route resolves, that external dependencies are
available, or that a production deployment is current. The module name in
source headers is “ASI Authenticate Node API”; the repository path uses
“Keystone Identity.” This documentation does not resolve that naming distinction.

## Status vocabulary

| Status | Meaning |
| --- | --- |
| Source-defined | A route, class, setting, or behavior is visible in repository source. This does not claim successful execution. |
| Tested | A named test/check passed for a stated revision and environment. |
| Deployed | Deployment evidence identifies the target and revision. |
| Production-verified | Runtime behavior was checked in the stated production environment and period. |
| Proposed | A design or behavior is described but is not established by source evidence. |
| Deprecated | No longer recommended; identify its replacement and migration expectations. |

Do not treat one status as evidence for another. In particular, source-defined
routes do not establish deployment, and passing a syntax check does not establish
correct behavior or security.

## Inherited design material

Several documents in this tree describe AION engine architecture, inference,
compute, and runtime proposals. Those proposals are not components of this
PHP HTTP application unless a specific source mapping is shown. See the
[documentation overview](../README.md) for the current source map.

