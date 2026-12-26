<!-- planwerk-agent: captured from b42labs/tally#230 -->

# A resource count leaves out deleted rows, and the gauge keeps them

**Summary**: Select `state!="deleted"` wherever an alert rule, recording rule or dashboard panel counts resources from `tally_current_resources`; a query that lists the platforms or clouds that exist reads every state.

The projection never removes a row. A deleted resource keeps its row under state `deleted` (`internal/reporting/projection/projection.go`), and the refresher exports it under that state. A sum over every state therefore counts each deletion since the cloud was first reported, and it only grows. In a load test on v0.6.0, `TallyResourceCountAnomaly` reported 13437 instances for a cloud that held 30, and it could not resolve. On the Fleet Overview, the deleted bar and line flattened the live counts.

The fix belongs in the query, not in the gauge. Dropping deleted rows in the refresher was rejected: the gauge is documented per state, and the deleted count stays available to whoever selects it. The Reporting API draws the same line, since its default `status=active` leaves deleted rows out.

Four places carry the filter:

- the record `tally:current_resources:sum` in `deploy/kubernetes/base/vmalert/rules.yaml`
- the `count(...)` clause of `TallyRecordedSeriesMissing` in the same file
- the Fleet Overview panel `Resources by type and state`
- the Fleet Overview panel `Resource count trend`

`rules_test.go` and `TestFleetOverview` in `dashboards_test.go` pin these four only, so nothing catches a new panel or rule without the filter. `roadmap/02-phase-2-reporting-dashboards.md` still shows the unfiltered expressions for the Fleet Overview panel and the anomaly rule. [[roadmap-documents-are-not-rewritten-to-match-the-build]] covers when such a roadmap line is edited.

`Clouds reporting` and the `platform` and `cloud` variables stay unfiltered on purpose. A cloud whose resources are all deleted is still a cloud the projection holds, and it stays countable and selectable.

## What follows from the filter

- The record and the guard on it count the same set. `absent()` of the record paired with an unfiltered `count` fires on a store that holds only deleted resources, where the record rightly writes nothing. A change to the record's selector changes the guard too.
- A `(cloud, resource_type)` pair with no live row gets no recorded sample, so the anomaly rule stays quiet for it. A pair that was empty for the whole baseline window has no baseline either, so a sudden fleet on it is not compared until the record has held samples for six hours.
- The filter depends on the cardinality limiter admitting `deleted` before any event sends a state. Otherwise a deleted row that the limiter folds into `other` counts as live. The admission rule itself is in [[metric-label-values-from-outside-are-bounded]].
