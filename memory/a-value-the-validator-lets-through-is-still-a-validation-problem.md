<!-- planwerk-agent: captured from b42labs/tally#302 -->

# A value the validator lets through is still answered as a validation problem

**Summary**: Answer a value that passes the kin-openapi validator and is refused later, by the generated wrapper's binding, by a handler's own parse of a time member, or when the answer is encoded, as the caller's 400 `urn:tally:error:validation` with a field error where the value can be placed, never with the library's error text.

Two layers of the Reporting API check a request before a handler runs: the kin-openapi validator (`newValidator` in `internal/reporting/httpapi/router.go`), then the parameter binding of the generated oapi-codegen wrapper. They parse by different rules, so passing the validator does not make a value usable. The validator reads one occurrence of a repeated query parameter and lets the request through, and the wrapper refuses to pick one. A date-time at second 60, such as `to=2026-03-01T00:00:60Z`, also passes the validator and fails the wrapper's parser.

The API promises one error shape, and a client is not meant to see which layer refused. Issue #185 found the gap: `NewRouter` had left `ChiServerOptions.ErrorHandlerFunc` unset, so the generated default answered `400 text/plain` with the binding library's message. A client that decodes every 4xx as a problem document failed on it.

For a new handler or parameter:
- The wrapper's refusals go to `writeBindingProblem`. It answers 400 with `problem.TypeValidation` and the detail `contractDetail`. For an `*InvalidParamFormatError` whose parameter the query carries, it adds the field error `query.<name>`, with the message `is given more than once` when the query repeats the parameter and `does not match the contract` when it gives the parameter once.
- A check a handler makes again on a value the validator accepted answers the same way: the same status, type and detail, and a field error that names the parameter. The reason is the one above. A client should not be able to tell which layer refused.
- The library's error text stays out of the response, because it can carry a submitted value. The hook decides from the request's query, not from that text. The text still reaches the log, where a submitted value can appear.
- A failure the hook cannot place on a parameter the query carries gets the detail alone and one Warn line, `binding the request parameters`, with the error attached. Such a failure is another error type, a nil error, or a parameter the query does not carry. The log line is the only place its cause survives.
- A rule the schema cannot express keeps its own detail, such as `group_by must name cloud and event_type`.

`TestRouterNamesTheParameterOfAValueEitherLayerRefuses` and `FuzzRouterAnswersARefusedQueryWithAProblem` in `validator_test.go` pin the shape of the answer without recording which layer refuses which value.

## A time member in a request body

The validator takes a second of 60 in a body too, and decoding it into a `time.Time` then fails with a `*time.ParseError`. `EstimatePrice` checks for that type with `errors.As` and answers 400 with `contractDetail` at `body.at`. Every other decode failure of a body the contract accepted stays a 500, because it is the service disagreeing with itself. Copy this shape for a new time member of a body.

## A value the answer cannot encode

`writeJSONStatus` sends the status before it encodes and ignores the encode error. `time.Time` refuses to marshal a year past 9999, so such an instant leaves a 200 with an empty body. December 9999 did this to the pricing operations, because the month ends on 10000-01-01, and `pricingModelAt` now refuses it with the detail `noPeriodDetail`. Check an instant derived from the request before the handler writes. The shared writer is unchanged.

## Known limits

- `CreateProjectRelation` (`valid_from`) and `UpdateProjectRelation` (`valid_to`) in `projectrelations.go` answer every decode failure 500, so a second of 60 there is a 500. No test covers it. `SyncCloud` answers any other decode failure 400 with a detail of its own.

The next two were seen while #185 was implemented, with `oapi-codegen/runtime` v1.7.0 and `kin-openapi` v0.149.0. Main has since taken a dependency update (`a42f430`). PR #187 observed both again at finalize, on head `808a0fb`, and does not record which module versions that head built with.

- A repeated `from` or `at` bound without an error, on `/api/v1/stats/events`, `/api/v1/events` and `/api/v1/stats/resources`. Refusing it was left out, because it needs a check in front of the validator and changes which requests are accepted.
- `limit=` (empty, given once) is answered `is given more than once`. Review attributed this to the validator writing the default into the query before the wrapper binds, so the hook reads a query the client did not send. The finalize pass observed the answer but did not check the cause.
