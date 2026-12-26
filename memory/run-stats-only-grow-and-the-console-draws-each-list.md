<!-- planwerk-agent: captured from b42labs/tally#135 -->

# A run's stats only grow, and the console draws every member of them

**Summary**: Never rename or remove a member of `runs.Stats`, `runs.CorrectionStats` or a type nested in them, and draw every new member on the console's run page in the same change, because the console decodes stored stats strictly into the current types and shows only what its page names by hand.

`readRunStats` in `internal/console/httpui/runstats.go` decodes `runs.stats` into `runs.CorrectionStats` for every run kind, with `DisallowUnknownFields`. The decoding is strict because a page that silently left out part of what a run reported would read as a run that reported less.

## Renaming or removing a member

Every stored run that holds the old name loses its counts, tables and links on the run page. The page says it cannot read the stats and prints the stored JSON instead. The rest of the page still answers, and nothing is logged. The row of a finalized run cannot be rewritten ([[finalized-runs-are-immutable]]), so the types have to keep reading it.

`run.json` copies the stats as stored, so the export does not show the break. A console older than the engine that wrote a run treats a new member the same way.

## Adding a member

The console uses the engine's types, so it accepts a new member at once and nothing fails if the page leaves it out. A new list needs all of these:

- A listing on `statsView`, a column set, and the rows in `buildRunStats`.
- A table in `templates/run.gohtml`, with the stats key as its table id, so a reader of `run.json` finds the list under the same name.
- Its length in the `view.Findings` sum. At 0 the page says `this run reported no finding` and draws no table.
- An entry in `allStatsFixture` and in the heading list of `TestRunStats`. Both are written by hand, so the test does not notice a list that neither of them names.
- Its name and row in `docs/reference/command-line/tally-console.md`.

A new count needs its own `<dt>` in `run.gohtml` and a mention in the same reference.

A new kind of rating gap reaches the stats this way too ([[rating-reports-gaps-instead-of-failing]]). Stored statement documents follow a similar rule ([[statement-document-types-only-grow]]).
