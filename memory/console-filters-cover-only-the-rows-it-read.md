<!-- planwerk-agent: captured from b42labs/tally#126 -->

# The console filters only the rows it read and says when the API held more

**Summary**: The console applies sorting, text filters, instants and windows to the rows it read, not to the whole Reporting API listing, so a page that read only part of a listing has to say so.

The console ships no JavaScript, so it sorts and filters in Go on the rows the handler holds (`table.go`). `GET /api/v1/resources` has no filter on time, so PR #126 applies the resource list's instant and window in the console too (`keep` in `fleet.go`). `status` is different: it is the API's own filter and covers the whole listing.

The cost of this choice is that beyond one page, a filter misses rows the API holds, and a row count covers one page.

## How to apply it

- `/resources` asks for 1000 rows, the most the API serves in one page (`resourcePageLimit`), so that its filters see as much of the fleet as one call holds.
- Call `paged()` on a listing when the API answered with a cursor or the request carried one, so its row count says "on this page". A list that fits one page gets no such label. `nextLink` carries the filters and table state to the next page.
- A view built from one page of a second read says it is incomplete too. The project page reads one page of the project's resources for its activity folds and says under the table when the API held more (`Partial`).
- The project registry read that names projects on the resource pages is the exception: it follows the cursor to the end of the list (`readRegistry` in `registry.go`).

See [[the-console-ships-no-javascript]].
