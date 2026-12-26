<!-- planwerk-agent: captured from b42labs/tally#293 -->

# Time at the limit is a total, held against the smallest size of each day

**Summary**: An instance is at the limit when the time its CPU or its memory spent above a share of the smallest size it had on each day adds up to more than a duration within the window, however short the stretches; disk and network rates are only ranked and have no threshold.

## Total time

The author settled on #293 that the duration is the total time above the threshold within the window. The longest unbroken stretch is a non-goal, because one sample below the threshold would reset a stretch and hide a saturated instance.

Each step above counts 300 seconds, at most the `active_seconds` of the day. A step equal to the bound is not above it, and a sum equal to the duration is not longer than it.

## The smallest size of the day

A resized instance is held to its smaller size for the whole day, because the larger size would hide the hours before an upsize. The price is that the hours at the larger size are held to the smaller bound too, so an upsize can add time on that day. The peaks in an answer are shares of today's size, so a long time above can stand beside a low peak.

## I/O is ranked, not judged

No disk or network rate is the limit of a flavor, so the report only orders the instances of a project by the mean rate over the window and shows the busiest hour beside it. No alert rule ships for instances at the limit, because no threshold fits every deployment. The report carries no rated cost, which would bind it to the engine database. Disk operations per second were left out: the usage queries file holds bytes per second alone, and a new key would change a file operators maintain.

## Limits that stay

- The `cpu` expression is a 15-minute rate, so a shorter burst reads lower than it was.
- Memory time on a partly active day can include shut-off hours where the store repeats the last sample, as a Pushgateway does. The cap at `active_seconds` bounds it, and a day the instance was never active stores 0. Review of #293 left the fix to a person. Gating memory on `(cpu) > 0` would tie memory time to the operator's CPU expression, and one query per active interval would multiply the full-cloud queries.
- The count sends one day-long `count_over_time` query per distinct size that has an instance above its bound, one after another. Review left running them concurrently or grouping them to a person, because it changes the load on a shared store.

See [[load-thresholds-are-fixed-when-a-day-is-measured]] and [[tally-reports-unused-resources-and-never-acts-on-them]].
