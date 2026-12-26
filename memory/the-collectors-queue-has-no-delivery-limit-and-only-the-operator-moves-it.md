<!-- planwerk-agent: captured from b42labs/tally#186 -->

# The collector's queue has no delivery limit, and only the operator moves it

**Summary**: The collector declares `tally-notifications` as a quorum queue with `x-delivery-limit=-1` unless `TALLY_OSC_QUEUE_TYPE=classic`, and never deletes, migrates or falls back from a queue that disagrees, so a change to the declare's arguments can force every deployed operator to move their queue by hand.

A classic queue lives on one node of a broker cluster, so its backlog is unavailable while that node is down. The collector relies on that backlog while it is down or its buffer is full.

## Why quorum is the default

A deployment gets the replicated queue without opting in. `classic` is the setting for a broker older than RabbitMQ 4.0 and for a queue that stays on one node. The variable first shipped in v0.3.0, and that release already defaults to `quorum`, so no release has carried `classic` as the default. Collectors up to v0.2.0 declare the queue without arguments.

The default has no compatibility path. An upgraded collector that sets nothing is refused until the operator sets `classic` or moves the queue (see [[upgrade-requirements-are-met-before-the-install]]).

## Why the limit is -1

From RabbitMQ 4.0 a quorum queue drops a message that came back more than 20 times. RabbitMQ 4.3.6 counts a delivery whose connection closed before the acknowledgement. It does not count a `basic.nack` with requeue.

The limit reaches the collector through its sessions. A session holds up to `TALLY_OSC_PREFETCH` deliveries unacknowledged. While the outbox refuses inserts, every reconnect and restart returns the same ones.

The limit is a declare argument, so the guarantee needs no operator step. A policy or operator policy that sets a positive `delivery-limit` on this queue still wins over the `-1`, and the collector cannot see policies.

## Why an older broker is refused

RabbitMQ 3.13.7 reads `-1` as a limit and drops a message on its first requeue. For `quorum` only, `requireQuorumBroker` in `internal/providers/openstack/osloamqp.go` refuses a major version below 4, or one it cannot read, before the session declares anything.

## Why the collector deletes nothing

Deleting a queue discards its backlog. A declare that disagrees with the existing queue gets a 406, the error names `TALLY_OSC_QUEUE_TYPE` and recommends no value, and the operator follows "Move the queue to another type" in `docs/how-to/openstack/connect-the-collector.md`. The text recommends no value on purpose: `classic` is the wrong answer for an operator who wants the quorum queue and has to move the old one. The collector never falls back to `classic`, because that would leave a cluster on the unreplicated queue without anyone knowing. The version gate's texts end on `set TALLY_OSC_QUEUE_TYPE=classic for this broker`, because an older broker takes no other setting.

`classic` sends no arguments, which is what every collector up to v0.2.0 declared. `quorum` sends `x-queue-type` and an `int32` delivery limit. The default declare is refused over a classic queue, and over a quorum queue declared without the limit. A new or changed argument can do the same to every deployed queue.

`classic` leaves the type to the broker. On a virtual host whose `default_queue_type` is `quorum` it creates a quorum queue with the broker's own delivery limit.

## What issue #160 ruled out

- A dead-letter exchange: with the limit disabled the queue dead-letters nothing.
- A stream queue: the collector acknowledges per message and requeues, which a stream does not offer.
- A quorum queue for `--dump`: its queue is exclusive and auto-deleting.

## The integration tests and the simulator run the default

The integration tests follow the default too, and a test that needs `classic` sets it. The simulator's compose stack sets no `TALLY_OSC_QUEUE_TYPE`, so it runs the type deployments get. Pinning `classic` there would keep the stack off that type.

## Testing the limit

Refused inserts alone do not exercise the limit, because they send a nack with requeue. A test built that way passes without the `-1`. `TestConsumerDeclaresAQuorumQueueThatKeepsEveryRequeuedDelivery` also abandons the delivery through closed connections (`abandonDelivery`), and that half fails without the argument.
