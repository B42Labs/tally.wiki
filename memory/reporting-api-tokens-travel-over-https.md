<!-- planwerk-agent: captured from b42labs/tally#252 -->

# A Reporting API token travels in plaintext only where a client allows it

**Summary**: Refuse a plaintext Reporting API URL before a token is sent unless that client's `*_REPORTING_INSECURE` switch allows it (the console and the vertical slice also accept loopback), which the in-cluster collector and console set to reach `http://reporting-api` inside their namespace, and have a new client answer redirects instead of following them.

Every client of the Reporting API sends its token in an `Authorization: Bearer` header on each call. An ingest token can write events for its `(platform, cloud)` pair, the console and the vertical slice hold a `read_all` token, and the simulator's registrar holds an admin token.

| Client | Plaintext allowed by | Follows redirects |
| --- | --- | --- |
| Collector sender and project refresher | `TALLY_OSC_REPORTING_INSECURE=true` | yes |
| Simulator registrar | `TALLY_SIM_REPORTING_INSECURE=true` | no |
| Console | loopback, or `TALLY_CONSOLE_REPORTING_INSECURE=true` | no |
| Vertical slice | loopback | no |

A new client sets `CheckRedirect` to return `http.ErrUseLastResponse`, so it never sends the token to a redirect target. The API documents no redirect. Go also drops the `Authorization` header when a redirect leaves the host, and it turns a redirected POST into a GET on 301, 302 and 303. The collector's two clients set no `CheckRedirect`.

A client that trusts a custom CA file clones `http.DefaultTransport` and sets only `TLSClientConfig`. A bare `&http.Transport{}` drops the proxy and the dial and handshake timeouts.

## Inside the cluster the token goes in plaintext

The collector and console components point their Reporting API URL at `http://reporting-api`, the Service in their namespace, and set their insecure switch. The link depends on neither the DNS name nor the certificate of the Gateway, and it stays inside the namespace. The token crosses the pod network unencrypted, and the manifests under `deploy/` define no `NetworkPolicy`. `TestTheCollectorPostsToTheReportingAPIOfItsNamespace` and `TestTheConsoleReadsTheReportingAPIOfItsNamespace` pin these URLs to a Service of the base.

## The collector's URL check

`ValidateServe` requires the reporting URL to be an absolute http or https URL with a host. It refuses http unless `TALLY_OSC_REPORTING_INSECURE=true`. A base path stays allowed, for a reverse proxy prefix.

A change that appends a path to the base URL must check the raw value for `?` and `#`:

- `url.Parse` leaves `RawQuery` and `Fragment` empty for a bare trailing `?` or `#`. A check on those fields passes the URL, and the appended path then lands inside the query or the fragment.
- Without the raw check, `https://host?tenant=acme` posts to `/` with `tenant=acme/api/v1/events` as its query, and the collector retries that forever.
