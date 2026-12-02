# Repository Conventions

**Status: Describes the visible repository layout; verify project tooling and conventions before relying on them.**

## Application structure

- `index.php` is the HTTP bootstrap and route-dispatch entry point.
- `Router/` contains route registration files.
- Feature code is organized under `Admin/`, `Authentication/`, `Bots/`,
  `Finance/`, `Internal/`, `Research/`, `System/`, and `User/`.
- Shared request identity, configuration, service, exception, and utility code
  is organized under `RequestContext/`, `Config/`, `Services/`,
  `Exceptions/`, and `Utils/`.
- `docs/` contains project documentation; its inherited AION design documents
  are not application specifications unless explicitly mapped to source.
- `.htaccess` contains Apache rewrite and header directives.

The source declares PHP strict types and uses the `Auth` namespace in many
files. Inspect the active autoloader and deployment layout before assuming a
standard PSR-4 installation: `index.php` contains the application's autoload
logic.

## Changes and documentation

Make focused changes, update directly related documentation, and link
implementation claims to source. Keep credentials, private data, and runtime
log contents out of documentation and commits. Do not infer a production URL,
service availability, or supported contract from comments and configuration
defaults alone.

## Validation

Choose checks based on the change. PHP syntax checks can verify parsing but do
not validate database integration, HTTP behavior, authorization, or deployment.
Record the exact check and environment when describing validation results.

