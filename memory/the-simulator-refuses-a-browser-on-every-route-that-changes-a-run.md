<!-- planwerk-agent: captured from b42labs/tally#88 -->

# The simulator's control endpoint refuses a browser on every route that changes a run

**Summary**: The control endpoint carries no credential, so every route on it that changes a run refuses a request carrying `Origin` or `Sec-Fetch-Site` with a 403, on top of binding loopback by default.

A loopback address, or a port published on `127.0.0.1`, does not keep out a page open in the developer's browser. Two weaker guards fail:

- A content-type check stops a form-encoded `POST`, but a bodyless `fetch` or `sendBeacon` sets no `Content-Type` and needs no preflight. Requiring a content type would break `curl -X POST`.
- A CORS preflight stops a cross-origin `PUT`, but a page that rebinds DNS to the endpoint sends it same-origin, with no preflight.

A browser appends `Origin` to every request that is neither `GET` nor `HEAD`, same-origin ones included. `curl` and scripts send neither header.

## For a new route

- A route that changes a run calls `fromBrowser(r)` in `internal/providers/openstack/simulator/control.go` first and answers 403 with a body that names what it refused. No middleware does this, and no test walks all routes.
- Test it with each header and assert that the state did not change.
- A `GET` route must change nothing, because the guard cannot rely on a browser marking it.

`POST /v3/auth/tokens` of the fake OpenStack API shares the listener. It changes no run and has no such guard.

## What is accepted

Anything else that reaches the address can still change the pace or end a hold, including every pod of a local kind cluster under the compose stack. The endpoint changes when the month goes out, never what it contains, so the worst case is a demo at the wrong speed or an early release.
