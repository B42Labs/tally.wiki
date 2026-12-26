<!-- planwerk-agent: captured from b42labs/tally#110 -->

# The tutorial tracks chain over one simulated month

**Summary**: Every lesson after the first continues from the state the lessons before it leave on one simulated month (seed 1, `2026-07`, `os-sim`, `SIM_FAULTS=held-back`): the core track releases and registers nothing, and the billing track prices and attributes the month, finalizes it, and books the held share as one correction.

The held-back switch keeps part of the month off the bus until a release, so the billing track has late events to book as a correction. Only the billing track sends `POST /release`. The project registry stays empty through the core track because registering the simulated projects is the billing track's work. Until then a run reports the six tenants as unregistered projects, and the metering lesson says why.

July 2026 is a past month that `pricing/2026-03.yaml` prices, so the lessons run without an edit to the month or the pricing.

The billing track continues from the state Watch the month in Grafana leaves: the cluster, the compose stack holding the held notifications, both databases, the export and the shell variables. Tear down your local Tally removes that state. It belongs to neither track. A reader who goes on to the billing track runs it after Book the late events as a credit note.

## The billing track finalizes last

The order is Discount a customer group, Pay a reseller a kickback, Attribute a tenant to its Gardener project, Finalize the month and export it, Book the late events as a credit note. A finalized period refuses `tally-engine run --period`, so finalization has to come after the three modelling lessons. In this order each modelling lesson is one more run that supersedes the one before it, the fourth lesson finalizes the last of them, and the fifth books one correction. Finalizing first would turn the three modelling lessons into corrections, and a reader would never see a discounted statement, a regular kickback report or a Gardener statement with `related_costs`.

## Choices that keep the chain intact

- The lessons register projects and relations by hand through the Reporting API, not with `SIM_REGISTER_PROJECTS=true`. That switch registers only as a simulator run starts, so using it mid-track means restarting the simulator, which discards the notifications the run holds. A file-mode `run --register-projects` beside the stack was also rejected: it needs four variables and an output directory to post the calls the attribution lesson makes by hand.
- Every relation carries `valid_from: 2026-07-01T00:00:00Z`. The default is the instant the relation is written, which lies after July, so the relation would not apply to the month ([[project-relations-are-temporal-and-attribution-exclusive]]).
- No project is both a member of the customer group and managed by the reseller, so each statement carries the adjustment lines of one lesson.

## For a change to a lesson

- A step that adds or changes state, such as a release, a registration, a run or a finalization, can change what every later lesson prints.
- A lesson names the state it starts from and gives a restore block for a new shell, so new state goes into those passages of the later lessons.
- Tear down your local Tally removes each export directory by name. Add a new one to its `rm -rf` line, or `TestTearDownRemovesEveryExportDirectory` in `docs/teardown_test.go` fails.
- A new shell variable goes into the `unset` line of Tear down your local Tally, which no test checks, and into the state list the lessons hand on.

How the shown output is kept true is in [[tutorial-output-is-captured-from-a-real-run]].
