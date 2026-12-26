<!-- planwerk-agent: captured from b42labs/tally#302 -->

# Rating lists what it cannot bill instead of failing

**Summary**: `rating.Rate` returns no error and lists each gap it cannot bill in its own `Result` field (`Unpriced`, `UnpricedTypes`, `Unreadable`), and `rating.RatePeriod`, which prices one resource, turns each of those lists into an error.

A resource type someone forgot to price must show up as a warning, never as a free month. An invoice that is short by a line has to say so. `Rate` therefore keeps every gap visible in `Result` instead of billing it silently.

## What Rate lists

- `Result.Unpriced` counts the resources skipped because their platform and resource type have no entry in the model, per platform and resource type, sorted. Its JSON tags let the run write the list into `runs.stats.unpriced` unchanged.
- `Result.UnpricedTypes` counts the drafts that a dimension priced by type billed at zero, because the draft carries no type or one the dimension names no price for. The run writes it into `runs.stats.unpriced_types`.
- `Result.Unreadable` counts the drafts whose usage held a value no quantity reads from, such as a flavor name or a boolean, per platform, resource type and field. That field is billed at zero. A `type` that is not a string is listed here too. A string of digits is read as a quantity, as a price written as a string is read as a price.
- An absent metric, a null, or a nil usage map is billed at zero and is not listed. Every dimension of the entry still produces an amount, so a record shows what it was held against.
- A state or type that the entry names no modifier for is billed at 1 and is not listed.

## One resource has no stats

`rating.RatePeriod` prices one resource for the Reporting API's estimate ([[a-price-estimate-is-rated-by-the-code-a-run-rates-with]]). It calls `Rate` and returns `ErrUnpriced`, `*UnreadableError` or `*UnpricedTypeError` where `Rate` filled a list. `writeEstimateError` in `internal/reporting/httpapi/pricing.go` answers each with 422 and the place in the body. `Rate` lists nothing for a negative quantity, so the handler refuses that itself.

## Text bounds

`fromText` reads a quantity from text only when the text is at most 64 bytes and its exponent lies within ±1000. Without those bounds, `1e2000000000` expands into a two-billion-digit integer when it is rounded, and `1e-2147483648` panics in the multiplication. `Rate` neither returns nor recovers from either. Text past a bound is refused and listed in `Result.Unreadable`, as a flavor name is. The estimate handler decodes with `json.Decoder.UseNumber`, so a client's number passes these bounds as text instead of going through a `float64`.

## Why a gap is listed, not raised

Each run over a period folds the same event history. A payload that crashed `Rate` would therefore stop every run over that period.

`ForPeriod` returns an error wrapping `ErrNoModel` for a period that no stored version covers. Rating that period against no model would bill every resource at zero, so the period is an error and not a free month.

## Adding a gap

A new kind of gap gets its own list on `Result`, with JSON tags if the run writes it into `runs.stats`. Do not add an error return to `Rate`, and do not bill a gap at a guessed price. Check the new list in `RatePeriod` and map its error in `writeEstimateError`. `RatePeriod` reads each list by name, so a list it does not check makes the estimate answer 200 with a zero amount.
