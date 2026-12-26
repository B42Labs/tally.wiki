<!-- planwerk-agent: captured from b42labs/tally#293 -->

# A missing measurement is a gap or `unmeasured`, never zero use

**Summary**: Never call an instance idle because nobody measured it: leave out a day on which the metrics pipeline was down, store NULL for a value the store has no usable answer for, and report `unmeasured` when the missing samples could change an idle or oversized finding; the instance load report claims only time that was measured and has no `unmeasured` finding.

#292 set this rule because a zero stored for an outage makes a busy instance look idle. `internal/reporting/instanceusage/measure/measure.go` and the query `ListInstanceUsageFindings` hold it:

- A value that does not parse (`NaN`, `+Inf`) and an instance a vector does not hold are stored as NULL. An instance that was never active on a day is the exception and stores 0 ([[ceilometer-series-do-not-prove-existence]]).
- An instance is covered when, on every active day, its CPU samples stand for at least half of its active seconds and its busiest hour is known, and its size has a numeric `vcpus`.
- A missing memory, network or disk value makes an instance `unmeasured` only when its CPU was low enough for that value to decide the finding.
- A day the pipeline was down for is not recorded, and the next pass tries it again.

Apply the same to any new measured column: store NULL when its value is unknown.

## The instance load report has no `unmeasured` finding

#293 made one a non-goal. The instance usage report needs it because it claims that nothing was used. The load report claims time that was measured above a threshold, so a missing sample does not count as above. `ListInstanceLoad` asks for no minimum share of the window: one counted day can put an instance on the list.

- The seconds above are NULL for an active instance that is missing from the highest-step vector, reads `NaN` or `+Inf` there, or has no size that day. NULL is not above any duration.
- `counted_days` is a figure of the cloud's window, the days measured under the current thresholds. It does not say on how many of them the instance has a value ([[load-thresholds-are-fixed-when-a-day-is-measured]]).

## Telling an outage from a quiet instance

A day is an outage when no active instance is covered. It is also one when an instance active all day was cut short, no instance active all day is covered, and the store has samples of any instance on less than half of the day's steps.

Review of #292 broke two earlier rules. Skipping only a day with no CPU sample at all let an outage of 13 to 23 hours record every active instance as `unmeasured`. Inferring an outage from one thinly sampled instance kept a whole cloud's days from being recorded. Asking for the cloud-wide step count on every day was rejected: a cloud whose VMs run only by day would never be recorded.

## Limits

- The daily mean divides by all 288 steps of a day, so a step without a sample counts as zero there. A stopped instance that reports nothing and one with a flat counter then read alike. No finding compares the mean. The I/O ranking of the instance load report does order by the mean disk or network rate, so steps without a sample, and days the instance was never active (stored as 0), lower its rank.
- A covered instance may lack samples for up to half of its active time, and a busy hour inside that gap is missed.
- Coverage counts CPU samples only. Memory, network and disk need only a value for the day.
- A network series named by a Neutron port id holds no instance id. Until the deployment relabels it or replaces the `network` query, an instance with little CPU use is `unmeasured`, not idle.
