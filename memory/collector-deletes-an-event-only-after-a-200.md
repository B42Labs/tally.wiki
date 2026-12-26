<!-- planwerk-agent: captured from b42labs/tally#173 -->

# The collector keeps a buffered event until a 200 covers it

**Summary**: The OpenStack collector acknowledges an event only after the event is committed to the SQLite outbox, and deletes an outbox row only after a 200 from the Reporting API, except a single event over 64 KiB that the API refuses with a 413; with `TALLY_OSC_REFRESH_PROJECTS` on, a Keystone project notification skips the outbox and is acknowledged whatever its refresh call answers.

After the acknowledgement the broker no longer has the message, and for an event the outbox holds the only copy. Delivery is at-least-once: the oslo `message_id` is the `event_id`, and the API deduplicates redeliveries and resent batches.

Rules for a change to the consumer or the sender:

- Insert an event first, then acknowledge it. A failed insert requeues the delivery and waits 1 s.
- The outbox runs with `synchronous=FULL`. The WAL default `NORMAL` survives a process crash but can lose a commit on power loss, after the acknowledgement went out. The price is an fsync per insert.
- At `TALLY_OSC_BUFFER_MAX_EVENTS` the consumer requeues what it holds, cancels its AMQP consumer and resumes below 90% of the bound. Events wait on the bus.
- Every status other than 200 keeps the batch, except a 413 for a single event over 64 KiB (see below). So does every transport error and a 200 whose body does not decode. Each one waits out a backoff from 1 s to 300 s. A wrong token retries until an operator fixes it.
- A 200 deletes the whole batch, refused items included. The API dead-letters a validation refusal. It stores a scope refusal nowhere (only an audit row names it), so a wrong `TALLY_OSC_CLOUD` loses the events it mislabels.

Size is the only reason the collector drops an event on its own:

- A body over 1 MiB is acknowledged and counted as unparseable. A mapped event over 64 KiB is acknowledged and counted as skipped.
- A 413 halves the batch. The sender keeps the smallest refused batch size as a ceiling until it restarts, and grows the batch back toward the configured size below that ceiling.
- A single event that draws a 413 is dropped only if it is over 64 KiB. Under that bound the 413 comes from the destination (an ingress, proxy or WAF), and dropping on the status alone would drain the outbox one event at a time.

The retry lives in the sender loop on plain `net/http`. This is a deliberate deviation from the `hashicorp/go-retryablehttp` row in `roadmap/00-conventions.md`: the sender retries the batch, not the request, and the next attempt reads the outbox again. Do not add a second retry layer under the loop.

## Project notifications skip the outbox

With `TALLY_OSC_REFRESH_PROJECTS=true`, `handle` in `internal/providers/openstack/osloamqp.go` takes `identity.project.created` and `identity.project.updated` before the mapping. It posts the project id to `POST /api/v1/project-refreshes`, waits at most 10 seconds (`projectRefreshTimeout`), and acknowledges the delivery whatever the answer was. The outcome counts on `tally_collector_project_refreshes_total`, and a refusal or a failure logs a warning.

Best effort is enough here. The notification carries no usage, the Reporting API reads the project from Keystone itself, and the next sync of a cloud whose entry sets `register_projects` registers or renames what a lost call missed ([[a-registered-projects-name-follows-keystone]]). A durable path needs an outbox schema migration on every collector. The consumer waits for the call because Keystone announces a project far more rarely than nova or neutron announce their resources.
