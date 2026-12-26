<!-- planwerk-agent: captured from b42labs/tally#290 -->

# Money is decimal and rounded once per line

**Summary**: Compute money, prices and billed quantities as `decimal.Decimal`, carry the quantities the engine derives (minutes and counters) at four places through the `money` package, round each billed quantity and state modifier to four places before it multiplies a price, round each dimension of each usage record once with `money.Round2` (two places, half away from zero), and make every total the sum of those rounded values; size values in event payloads stay `float64` until rating converts them, and a decimal becomes a float only through `money.Sample`, for a Prometheus gauge.

A total must equal the sum of the line items shown. Binary floats drift, and rounding a total on its own breaks that equality, so every aggregate sums rounded values instead.

Rounding runs per usage record, so each split adds a rounding step. A month with a split can differ by a cent from the same month without one.

Never sum amounts in different currencies. Each pricing-model version has one currency, initially `EUR`.

Construct decimals from strings or integers only, and divide with `money.Div`, which uses an explicit 28-digit precision. The `forbidigo` rules cover `decimal.NewFromFloat` and `InexactFloat64`, so review has to catch other float paths. Never derive a billed amount from a float, including a float made for a metric.

## Leaving decimal form

A Prometheus gauge holds a `float64`, and alert rules compare rated amounts and budgets there. `money.Sample` is the one conversion for that, and nothing computed from its result is billed. The lint rules do not catch a direct `d.Float64()`, so use `money.Sample(d)` and look for the direct call in review.

## Usage quantities have four places

The engine carries `minutes` and every counter metric as a `money.Quantity`, rounded and rendered at `money.QuantityPlaces` (4) through `money.Minutes` or `money.RoundQuantity`. A count of events is a `Quantity` too, so a record stores `812.0000` where the worked examples show `812`. Do not write it back as a bare integer. A metric moved between `kind: events` and `kind: metricsql` would then hold two JSON number shapes under one name, including in records of finalized runs that nothing may rewrite (see [[finalized-runs-are-immutable]]).

## A line is computed from the numbers it shows

`rateDraft` in `internal/engine/rating/rating.go` rounds each dimension's quantity and the draft's state modifier with `money.RoundQuantity` before either one multiplies a price. A statement renders both at four places. Rounding them only where they are rendered would print one number and charge from another: a collector that reports `10.00005` GB is billed for the `10.0001` on the line. `TestRateRoundsToTheRenderedScale` pins this.

The type modifier appears on no statement, so rating applies it as the model carries it. The `hours` a statement prints are display only and are never used in math.

Any code that shows a rated quantity or a state modifier rounds it to the same scale first, so a line never shows a number its amount was not computed from.

## Size values arrive as floats

The payload envelope decodes `size` with `encoding/json`'s default, so a JSON number is a `float64`. Metering copies it into the usage object without arithmetic, and rating reads it back as a decimal. The engine does no arithmetic on a size held as a float.

Do not switch the envelope to `json.Number` to remove the float. `timeline.Build` compares sizes by deep equality, so `4` and `4.0` would differ and split an interval in every consumer of the fold.
