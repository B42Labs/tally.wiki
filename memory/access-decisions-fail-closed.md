<!-- planwerk-agent: captured from b42labs/tally#4 -->

# Access decisions fail closed

**Summary**: An access decision the code does not recognize is refused: an unknown role is an error, an unknown security scheme answers 401, a route with no rule in the dispatch table answers 500, and a project token with no projects cannot be stored.

- The contract declares one security scheme per credential store: `ingestToken`, `apiToken` and `internalToken`. The request validator lets these three through without checking a credential (`enforcedSchemes` in `router.go`). Any other scheme name answers 401 with `WWW-Authenticate: Bearer`.
- `newAuthDispatch` in `authdispatch.go` checks the credential after routing and picks the guard by method and chi route pattern. A pair the table does not name answers 500 and never reaches its handler. Add a line there for every new operation. A `nil` guard serves the route without a credential, as for the probes and `/metrics`.
- The validator reads the whole body before any credential is checked, so `limitRequestBody` caps every body at 8 MiB ahead of it. Whatever runs before the dispatch runs for anonymous callers.
- `auth.ResolveProjectScope` matches the role against an allow-list. A role this build does not know is an error and never an unfiltered scope, so a token row written by a newer build reads nothing.
- `ResolveProjectScope` returns `Scope{Unfiltered, Refs}`. Filter on `Refs` whenever `Unfiltered` is false. A project token stays filtered when `Refs` is empty, because a registry id that names no project narrows the scope and never widens it.
- The `api_tokens_project_scope` CHECK constraint refuses a `project` token whose `project_ids` is empty.
- A token lookup that fails with any error other than `pgx.ErrNoRows` answers 500, so a database outage does not read as a bad credential.
- A set `TALLY_REPORTING_OIDC_JWKS_URL` refuses startup, because no OIDC provider exists yet.
- The deployment sets no `TALLY_REPORTING_AUTH_MODE`, so the dev cluster keeps authentication enforced. `disabled` skips the guards and logs one WARN at startup.
