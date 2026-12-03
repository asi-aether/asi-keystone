# Security Documentation

**Status: Source references are descriptive; no security assessment, certification, or deployment assurance is made here.**

The PHP application contains authentication and CSRF middleware in
`index.php`, user authentication handlers in `Authentication/`, node request
identity handling in `RequestContext/`, and authorization-sensitive route and
controller code across `Router/`, `Admin/`, `User/`, `Finance/`, and
`Internal/`. Security properties depend on the complete request path,
environment configuration, database behavior, and deployment.

The documents in this section provide review topics, not a finding that a
control is implemented or effective:

| Topic | Document |
| --- | --- |
| Authentication source paths and verification limits | [Authentication and authorization](authentication-authorization.md) |
| Assets, threats, and trust boundaries | [Threat model](threat-model.md) |
| Isolation, secrets, and safe execution guidance | [Secure execution](secure-execution.md) |
| Audit event guidance | [Auditability](auditability.md) |

Review current source and deployment configuration before asserting a control.
Do not include credentials, user data, or sensitive runtime log contents in
documentation.

