<!-- planwerk-agent: captured from b42labs/tally#250 -->

# A console page answered 500 or above never prints the error

**Summary**: `tally-console` puts an error's text only on a page answered below 500 and prints the heading and `the details are in the log of the console` from 500 up, so every failed page goes through `failFrom` or `fail` and every failed read is tagged with the side that failed.

What `pgx` and the HTTP client report names database hosts and the address of the Reporting API, and people reach a deployed console over the network. A reviewer can check one rule by status, and a new call site cannot get it wrong. The cost is that a stored document that does not decode (503) loses its diagnosis on the page too. The log keeps the whole error at every status, at ERROR from 500 up and at WARN below.

## What a change has to keep

- Tag an error where the handler receives it, with `apiFailed`, `storeFailed` or `documentFailed`. The heading is all that tells the viewer which side failed, and an untagged error is answered 500 `the page could not be built`.
- A page answered 200 may print error text in a note that stands for a part it could not build, such as an export refusal or run stats that do not decode. Those notes diagnose stored documents. Never put a database or transport error into one: a failed read fails the page.
- Record each read in the provenance panel before you check its error ([[every-console-page-lists-its-reads]]). On a 500 page the panel is the only place that can name the failed read.

## Which API answers reach the viewer

`failFrom` in `internal/console/httpui/errors.go` maps them.

| Reporting API answer | Console status | Heading |
| --- | --- | --- |
| 404 | 404 | `the Reporting API holds nothing under that id` |
| 401, 403 | 502 | `the Reporting API refused the configured token` |
| 422 `history_too_long` or `result_too_large` | 502 | `the Reporting API refuses a read this large` |
| 400, any other 422 | the API's | `the Reporting API refused the request` |
| any other status, or a failed call | 502 | `the Reporting API call failed` |

A 400 or 422 can come from what the viewer sent, a mistyped cursor for example, and the API's text says what to fix. Any other 4xx except 404 describes the console's own call. #250 planned to pass every other 4xx through, and review narrowed that, because a 405 or 429 would read as the viewer's mistake. The two capacity types are 422, but the viewer cannot get under the bound (the console chooses the overview window itself). They are therefore logged at ERROR and counted as 502 ([[unpaginated-reads-refuse-above-a-bound]]).
