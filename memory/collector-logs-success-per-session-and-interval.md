<!-- planwerk-agent: captured from b42labs/tally#174 -->

# The collector logs per session and per interval, not per notification or batch

**Summary**: The collector logs one Info line per AMQP session that reaches consuming and one `summary` line per interval, idle ones included, and never an Info line per notification or batch; both lines stay out of `--dump`.

`(*Consumer).session` in `internal/providers/openstack/osloamqp.go` logs `the AMQP session is established, consuming` with `queue`, `exchanges` and `topics` each time a session reaches consuming. `Summary` in `internal/providers/openstack/summary.go` logs `summary` every `TALLY_OSC_SUMMARY_INTERVAL_S` seconds (60 by default) with the counts since the previous line and the state of the session and of the outbox. Both lines are Info. `TALLY_LOG_LEVEL=WARN` hides them, and no interval value turns the summary off: `Load` refuses zero and negative values. The summary is logged even when every count is zero, so a collector at rest keeps reporting itself.

The provider has two other Info lines, and both follow rare events rather than traffic. `an exchange appeared on the broker, bound it` is logged when a missing exchange gets bound. `the outbox has drained, resuming the consumer` is logged when a consumer paused at the outbox bound resumes.

A notification that maps to an event, and a batch the Reporting API accepts in full, log nothing. Failures log per item at Warn or Error instead. The consume path (`handle` in `osloamqp.go`) logs each delivery it cannot use. The sender (`internal/providers/openstack/sender.go`) logs each event the Reporting API dead-letters at Warn, and each failed batch and each event it drops as too large at Error. These lines name the delivery or event that failed, which a count cannot do.

A line per delivered batch was the other option. It stays silent on a cloud at rest, which is the case the summary covers. A batch that does not fill waits one flush interval (`TALLY_OSC_FLUSH_INTERVAL_S`, 5 seconds by default) before the next one, so such batches come at most about 17,280 a day. A full batch goes out at once, so on a busy cloud the batch count follows the event volume and the batch size instead.

`--dump` logs neither line. `run` returns from `openstack.Dump` before it calls `serve`, which starts the summary, and `dumpSession` never calls `session`. The logger and the dump's notification lines share stdout, and `docs/how-to/openstack/verify-a-deployment-with-the-dump.md` counts that stream with `wc -l`. The dump still logs its missing-exchange warning and the `an exchange appeared on the broker, bound it` line, because `dumpSession` runs the same exchange watcher. Any new log line in dump mode changes that count, so it needs that guide to change with it.
