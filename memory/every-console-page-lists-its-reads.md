<!-- planwerk-agent: captured from b42labs/tally#124 -->

# Every console page lists the reads that produced it

**Summary**: Every console page ends with each Reporting API request and engine store read behind it, so a handler records every read it makes with `src.api(request)` or `src.query("<name>")`, a failed one included.

The console mixes two sources, the Reporting API over HTTP and the engine database. A number is only traceable if the page says which one it came from. Issue #124 also wanted the console to double as a tour of these interfaces.

## How to apply it

- An API client method returns the `Request` it made beside the model, also when the call fails. Pass it to `src.api` before checking the error.
- After a store call, and before checking its error, pass `src.query` the query's name from `queries.sql`. A store method that runs several reads, such as `LoadRunExport`, is listed under the method's name.
- The footer "Where this page came from" in `layout.gohtml` also renders on error pages, so a page that failed halfway shows what it got to. A page that read nothing says so.

Some page tests count the footer entries. A new page needs its own assertion.
