<!-- planwerk-agent: captured from b42labs/tally#160 -->

# The collector's broker account is held to the notification topics

**Summary**: The collector and `--dump` run under a broker account that may configure and write only their own queues, read only those and the listed exchanges, and bind only the notification topics, so a change that needs a new broker operation, queue name or exchange has to change the documented account and its test.

The service exchanges carry RPC as well as notifications, and an RPC request context holds a Keystone token. Read permission on a topic exchange allows a binding under any routing key, so the three permission patterns alone let the account bind `#` on `nova`. A topic permission per exchange closes that. The broker checks it when a binding is made, so it has to be in place before the account is first used.

The collector passively declares the service exchanges, declares and binds its own queue, and consumes from it. It publishes nothing, declares no exchange and deletes nothing. It creates no account or topic permission either, because that needs administrator rights it must not hold.

A change that consumes another exchange adds it to the read pattern and gives it a topic permission, as the Keystone project refresh steps in `docs/how-to/openstack/connect-the-collector.md` do.

## The read pattern lists exchanges that do not exist yet

A passive declare needs a permission on some releases:

| RabbitMQ | Permission a passive declare needs |
| --- | --- |
| 3.13.7, 4.0.9, 4.1.8 | none |
| 4.2.9, 4.3.1, 4.3.6 | any one of configure, write or read |
| 4.3.0 | configure |

Where the broker checks it, an exchange outside the account's patterns answers 403 whether it exists or not. The session then fails instead of skipping a missing exchange. The read pattern therefore lists every exchange in `TALLY_OSC_EXCHANGES`, missing ones included.

This leaves a gap that review kept on purpose. RabbitMQ 4.3.6 refuses a topic permission for a missing exchange, so the account is unrestricted on that exchange from the moment it appears until the operator repeats the call. The guide says to repeat it and then to check `list_bindings`, because a binding made in between stays. Granting read only on existing exchanges would close the gap, and was not taken.

The documented account fails every session on RabbitMQ 4.3.0. The docs state this and offer no second set of patterns.

## What pins it

`TestConsumerAndDumpRunUnderTheDocumentedPermissions` in `internal/providers/openstack/amqp_integration_test.go` creates the account and runs a consumer and a dump under it, with a quorum and a classic queue. It reads the how-to and fails when the page loses the `add_user` call, the configure and write patterns or the topic patterns. It does not compare the read pattern, so check that one by hand.

The test runs on the floating image `rabbitmq:4-alpine`, so a RabbitMQ release that changes a permission check can turn it red without a code change.
