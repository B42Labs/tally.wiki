<!-- planwerk-agent: captured from b42labs/tally#160 -->

# The collector declares only its own queue

**Summary**: The collector never declares an exchange and unbinds nothing: it probes each configured exchange passively, binds those the broker has and any other once it appears, and consumes only its own durable queue under the fixed name `tally-notifications`, never oslo's default queues, so a binding made under an earlier configuration keeps delivering after the setting changes.

- A topic exchange copies each message to every bound queue. A queue of its own gives the collector every notification and leaves Ceilometer's copies alone. A queue that another listener also consumes would split the messages with that listener.
- The exchanges belong to the OpenStack services, and their options differ per deployment. The passive declare checks that an exchange exists without stating its options. An active declare with another durability than the service's makes the service's own later declare fail with 406 `PRECONDITION_FAILED`. It also needs `configure` permission on the service exchanges, which the collector should not hold.
- A failed passive declare closes the AMQP channel, so each probe runs on a channel of its own (`exchangeExists` in `internal/providers/openstack/osloamqp.go`). Only a 404 counts as missing. Any other refusal ends the session, including the 403 that some RabbitMQ releases answer for an exchange outside the account's permission patterns.
- A missing exchange is logged and skipped, and the others are bound. `watchExchanges` probes the missing ones again after 1 s, doubling to 60 s, and binds each once it exists. A fresh cloud is normally in this state, because glance declares its exchange with its first notification. What a service publishes before the bind is not collected.
- The session fails when none of the listed exchanges exists, so that a wrong vhost does not read as a ready collector. The connect loop then retries, 1 s doubling to 60 s plus up to 1 s of jitter.
- A session with a skipped exchange counts as connected, so `/readyz` passes.
- Only exchanges found missing when the session starts are watched. A bound exchange that is deleted and declared again is not bound again until the next session.
- `TALLY_OSC_REQUIRE_EXCHANGES=true` fails the session on any single missing exchange. The simulator's compose stack sets it, because the simulator takes a consumer on `tally-notifications` to mean that the queue is bound. `deploy/compose/compose_test.go` pins the setting.
- `--dump` reads the same bindings through a server-named, exclusive, auto-delete queue with automatic acks, so it takes nothing from a running collector.

## The queue name is fixed

Issue #160 decided against a setting for the queue name. oslo.messaging declares a default queue per notification priority (`notifications.info`, `notifications.error` and so on) before it publishes. On a cloud without Ceilometer nothing reads those queues, and without a policy they grow until a broker alarm stops every publisher.

Consuming `notifications.info` would not solve that. It covers one priority, shares messages with Ceilometer where that runs, and binds the collector to the arguments oslo declared the queue with. The operator caps the default queues with a broker policy instead ("Cap the default notification queues" in `docs/how-to/openstack/connect-the-collector.md`). The collector creates no policy, because that needs administrator rights it must not hold.

## Old bindings stay

The collector adds bindings and never calls `QueueUnbind`, and `tally-notifications` is durable. Removing an exchange or a topic from a setting, or changing its default, leaves the old binding delivering until the queue is deleted or somebody unbinds it. A loss that the new value causes shows only then.

The move of the default from `cinder` to `openstack` is such a case. Where cinder sets `control_exchange = cinder`, an upgraded collector keeps receiving volume notifications through the old binding and stops once the queue is recreated. The upgrade section of `docs/how-to/openstack/install-the-debian-package.md` has a step that lists that binding. A change to a default exchange or topic needs the same kind of step.

## No metric or alert for a missing exchange

Issue #159 ruled out a metric and an alert rule for a missing exchange. A missing exchange is a normal state on a fresh cloud, and the warning, the line that reports the bind and `TALLY_OSC_REQUIRE_EXCHANGES` cover it. The collector has no `tally_collector_missing_exchanges` gauge.

The cost is that a misspelled exchange name looks like a service that has not published yet. A session warns about it once, then the collector probes it without logging again while `/readyz` passes.
