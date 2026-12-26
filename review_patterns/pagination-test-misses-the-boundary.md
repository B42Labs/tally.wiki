<!-- planwerk-agent: captured from b42labs/tally#291 -->

# Review Pattern: Pagination Test That Never Reaches the Boundary

**Review-Area**: testing
**Detection-Hint**: A page-walk test with only a shorter last page; walk fixtures whose rows all differ in the first sort column, carry whole-second timestamps or fill every sort-key column
**Severity**: WARNING
**Category**: testing
**Applies-When**: A change adds a paginated list, or edits a cursor, a sort key or the page trimming
**Sources**: b42labs/tally#5, b42labs/tally#18, b42labs/tally#291

## What to check

- Is there a walk whose limit equals the row count? It must return one full page and a null `next_cursor`.
- Do rows tied on the leading sort column straddle a page boundary, so that the tie-breaker in the cursor decides where the next page starts?
- Does a timestamp in the sort key carry a sub-second part, so that a cursor that loses precision fails the test?
- Can a column of the sort key be empty? `decodeCursor` refuses an empty key, so end a page on such a row and follow the cursor through the API.
- Does the test compare the joined pages with the unpaginated answer, not only the page sizes?
- Does every new list get these cases, and not only the first one?

## Why it matters

The test passes while the list sends a useless cursor, loses rows or repeats them. Review showed each by mutation: trimming with `>=` produced an extra empty page only in the exact-fill walk, dropping `event_id` from the cursor comparison lost two events, and formatting the cursor as RFC 3339 without fractions served one twice. A correction delta can carry an empty project id, which the deltas cursor has to send as a statement key, and no walk through the API covered that until review asked for one.
