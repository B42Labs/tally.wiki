<!-- planwerk-agent: captured from b42labs/tally#67 -->

# A simulated month is reproducible from its seed, period and cloud

**Summary**: The same seed, period, cloud and `--faults` switches republish byte-identical notifications and another cloud or month gets fresh ids, but turning on `pre-existing` or `missing-create` reassigns message ids; an unbilled notification draws its ids from the noise stream so that adding one renumbers no booked event, the Gardener and CI workloads follow the period's working-day calendar, and the oracle's traffic rows also depend on `--metrics-interval`.

Within one build, the same seed, period, cloud and switches render byte-identical notifications. The collector books the oslo `message_id` as `event_id`, so ingestion drops a rerun ([[ingestion-deduplicates-on-event-id-and-timestamp]]). Another cloud or month gets fresh resource and message ids, so two simulated clouds that share one Reporting API do not collide on `event_id`.

The salt is `identifierSalt` in `internal/providers/openstack/simulator/workload.go`, which hashes the cloud and the billing month. No shape stream takes the cloud, so the shape of a month never depends on it.

`GenerateMonth` in the same file states the rules:

- An identifier comes from the identifier stream, never from the shape stream.
- What happens, when, and so how many identifiers a month draws come from the shape stream and the period's calendar, never from the value of an identifier.
- Message ids are drawn after the schedule is sorted, so they run in instant order. That is also the publication order when no switch is on.

The resources a month churns (shoot workers and their root volumes, claims, load balancers, CI runners) take their ids from the identifier stream at the moment of creation, because the calendar decides how many there are.

## Fault switches

A month with every switch off renders what it would render without the switches, because each switch draws from a stream of its own ([[the-oracle-states-the-cloud-whatever-a-fault-switch-publishes]]).

`pre-existing` and `missing-create` move creates across the period start, which changes the sorted schedule that the message ids are drawn over. Such a run beside the plain month of the same seed, period and cloud leaves the Reporting API holding the period twice. Publish it under another `SIM_CLOUD`, or reset the reporting database first. `duplicates`, `reordering`, `refused-shapes` and `held-back` keep every booked id.

The message id of a refused twin is the one id that does not change with the cloud or month, because a fault stream carries neither. No collector stores it.

## Unbilled notifications have a stream of their own

Render a notification that the collector books nothing for with `g.noise` (`noise.go`), not with `g.emit`. The daily `compute.instance.exists` audits are the one exception. `audits()` writes them as `Transition` literals with the same `noise` flag, because an audit names an instance and not the project it runs in.

Every such notification follows two rules:

- Its message id, and the id of anything that only unbilled notifications name, comes from the noise identifier stream (`g.noiseIDs`), never from the identifier stream.
- Its instant costs no draw from a shape stream. It is a fixed offset from a booked instant or from the month start.

The reason is `event_id`. If unbilled notifications took message ids from the identifier stream, the ids of the booked events would depend on how many unbilled ones stand between them. One more noise type would then renumber later events, and a rerun of an ingested period would store them a second time. A salt carrying a catalogue version was rejected: it renumbers every event on each catalogue change, so a rerun still stores a second full set.

Three cases differ:

- `image.create` is unbilled but goes through `g.emit`, so it takes its message id from the identifier stream.
- The attachment record in the booked `volume.attach.end` payload takes its id from the noise stream. The mapping does not read it.
- A shoot's security group id is drawn from the identifier stream in `newGenerator`, beside its network, subnet and router ids, although only unbilled notifications name it. The draw predates the noise stream, and taking it off the identifier stream would renumber every identifier drawn after it.

A type that the mapping starts to book moves from `g.noise` to `g.emit`. Its message id then comes from a booked stream, so it can shift the ids booked after it.

`TestTheNoiseDrawsItsMessageIdsFromItsOwnStream` holds the message id of every noise transition, the audits included, to the noise stream. `TestNoiseReachesForNeitherOfTheOtherTwoStreams` parses only `noise.go`, so it does not see the `g.noise` calls in other files, such as the `.start` halves in `lifetime`.

## The real calendar

The classic tenants' steps do not depend on which weekdays a month has. The Gardener shoots and the CI tenant draw their instants on the working-week profile in `profile.go`, where office hours from Monday to Friday weigh most. The working days are those of the real calendar of the simulated month. The author chose the real calendar so that a dashboard over a simulated period shows office hours and weekends where that month has them.

As a result:

- Two months of the same length keep the classic tenants' notifications at the same offsets from the month start.
- The shoot and CI activity follows each month's working days, so a whole-month total of that activity differs from one period to the next.
- A test that compares offsets across months filters on `Transition.Workload`, as the offset subtest of `TestGenerateSaltsIdentifiersWithPeriodAndCloud` does.

## Traffic and usage

The metric series change no notification. The traffic jitter draws from `metricsStream` in `metrics.go`, a stream salted on its own, and `UsageOf` in `usage.go` draws nothing.

The oracle's `traffic` rows depend on `--metrics-interval`. `instanceSteps` reads an instance's state and the hour's weight at each step's start, and each step rounds its own integer division, so another grid can move a figure by far more than a rounding remainder. `oracle.json` does not hold the interval, although it holds the seed, period and cloud. The run's `starting` log line records it as `metrics_interval`. A reader takes the interval from that line and reads an intended egress figure only from an oracle that run wrote.

`compare` does not check these rows. It leaves counter dimensions out, because `increase()` extrapolates a counter over the edges of its window, so an export's `egress_gb` is not expected to equal the oracle's bytes.

## Across builds

A build that adds, drops or moves a booked transition can shift the message ids that come after it on the same stream. Republishing an ingested period under that build stores the shifted events beside the ones already ingested, because ingestion keys events on `(event_id, timestamp)`.

A new workload that draws from the shared streams renumbers every identifier and message id drawn after its first draw. Give a new workload streams of its own, as the volume copies, file shares, bare-metal servers and buckets have, so the ids the existing workloads book do not move.

No subcommand of `tally-reporting-admin` deletes events one at a time. The reset that removes ingested events is `migrate-down-to 0` followed by `make migrate`, which empties the reporting schema. For the dev cluster the full reset is `make down && make up`. `make simulator-down` removes the compose stack and its volumes and leaves the dev reporting database alone.
