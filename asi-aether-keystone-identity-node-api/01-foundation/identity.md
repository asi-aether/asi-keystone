# Keystone Identity Node API

**Status: Repository identity follows its directory name; PHP source headers use “ASI Authenticate Node API.”**

## Purpose and scope

This repository contains a PHP HTTP application for authentication and account
workflows, user and administrative operations, finance, internal node APIs, and
other platform features. The module entry point is [`../../index.php`](../../index.php).
The repository name and application header do not by themselves establish the
official product name or a production service identity.

## Source-defined boundaries

- `Authentication/` contains signup, login, refresh, logout, verification,
  password-reset, two-factor, and WebAuthn handlers.
- `Router/` registers route groups and maps routes to handlers.
- `RequestContext/` contains identity/context types and node-authentication
  middleware.
- `Admin/`, `User/`, `Finance/`, `Internal/`, `Research/`, `Bots/`, and
  `System/` contain feature handlers and controllers.
- `Services/`, `Config/`, `Utils/`, and `Exceptions/` provide supporting
  application behavior.

These are source organization boundaries, not claims about independent
deployments, ownership of external systems, or verified runtime behavior.

## Related documents

- [Development status](development-status.md)
- [Repository terminology](terminology.md)
- [System architecture scope](../02-architecture/system-architecture.md)
- [Documentation overview and source map](../README.md)

