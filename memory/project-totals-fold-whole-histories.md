<!-- planwerk-agent: captured from b42labs/tally#27 -->

# A per-project total folds whole resource histories

**Summary**: To total what a project ran, fold the whole history of every resource the project holds an event of, count only the intervals that carry its `project_id`, and read `created` and `deleted` from the project's own events.

An ownership transfer writes the new project onto the event that moves the resource. A history narrowed to one `project_id` therefore ends before the transfer and folds into an interval that never closes. The first version of the project summary read histories that way, so the old owner kept accruing a transferred resource while the new owner accrued it too.

An interval filter alone does not fix this, because every interval of a narrowed history already carries the project. The read has to take each resource whole.

- `ListProjectFoldEvents` selects the resources the project holds an event of in its cloud and reads each one's history up to `to`. `stats.Summarize` folds each history with `timeline.Build` and adds up the project's intervals.
- `created` and `deleted` come from a second fold over the project's events only, because a transfer moves a resource and not its birth.
- Events before `from` are read, because they say what was running when the window opened.
- An open interval ends at now before it is clipped to `to`, so a `to` in the future bills no time that has not been served.

Narrowing the read to the project's own events is the bug this decision rules out. The count that guards a whole-history read has to count the joined set too ([[unpaginated-reads-refuse-above-a-bound]]).
