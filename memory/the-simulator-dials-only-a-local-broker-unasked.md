<!-- planwerk-agent: captured from b42labs/tally#63 -->

# Simulated notifications are unmarked, so the simulator guards the broker

**Summary**: A collector books the simulator's notifications as real usage because they deliberately carry no marker, so `run` and `replay` refuse a broker that is not on loopback unless `--allow-remote-broker` is given.

The simulator exists to feed the unmodified collector the notifications a real deployment publishes. A notification carries no cloud that the collector reads, so a collector on a production broker books a simulated month as real usage under its own `TALLY_OSC_CLOUD`. No subcommand of `tally-reporting-admin` deletes events one at a time. The reset that removes them is `migrate-down-to 0` followed by `make migrate`, which empties the whole reporting schema. The likely mistake is a production `TALLY_OSC_AMQP_URL` copied into `TALLY_SIM_AMQP_URL`.

Issue #63's review weighed marking the notifications against asking for confirmation of the destination. A marker would either change what the collector books in production or make the rendered notifications differ from real ones. The project chose the confirmation.

- `EnsureLocalBroker` in `internal/providers/openstack/simulator/publish.go` accepts `localhost` and loopback addresses. `connect` in `cmd/tally-openstack-simulator/commands.go` calls it before dialing, unless `--allow-remote-broker` is given.
- `simulator.Connect` has no such check, so a new caller has to make it.
- The refusal names the host and never the URL, which carries the password.
- The compose stack passes the flag because its broker is a container beside the simulator. `deploy/compose/compose_test.go` requires the flag there.
- The check reads only the host in the URL. A tunnel or port-forward that listens on loopback and ends at a production broker passes it.
