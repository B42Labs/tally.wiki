<!-- planwerk-agent: captured from b42labs/tally#165 -->

# A notification mapping is checked against the emitting service's source

**Summary**: Before you map or remap a notification type, read in the emitting service's source, at a pinned commit, which notifications the operation sends and what each payload holds at that moment, because hand-written fixtures, the simulator and its oracle can repeat the mapping's assumption and pass with a wrong one.

The tests compare the mapping, the golden fixtures, the simulator and the oracle with each other. None of them knows what OpenStack sends.

Resize shows it. Until #162 the table booked `compute.instance.resize.end`, which the source host sends before the destination applies the new flavor. The fixtures had `state` `resized` on that notification and `active` on `finish_resize.end`, the reverse of what nova sends, and the simulator rendered the same. The collector tests, the oracle and an end-to-end month agreed. A user found the error on an OSISM 2025.1 cloud, where a reverted resize kept the larger flavor booked.

Load balancers show it again. Until #165 the fixture of `octavia.loadbalancer.update.end` carried two listeners and one pool, the simulator rendered both lists and the oracle booked the size from them. No octavia release examined sends either list, so on a real cloud a rename reset the counts to zero.

[[the-oracle-shares-no-code-with-what-it-checks]] keeps the code independent. That does not make the assumption independent.

## What to read for

- Which `.end` carries the new size or state. An operation that spans two hosts can send an `.end` before the change applies, as nova's source-host `resize.end` does.
- What `state` and size the payload holds when that `.end` is sent.
- Which members the serializer leaves out. octavia-lib's `to_dict` drops every list, and a count read from an absent list is zero ([[a-size-no-notification-carries-comes-from-a-sync]]).
- Whether the code produces the shape the service's documentation shows. The sample in octavia's admin guide carries `listeners` and `pools`, and no code path of 2025.1, 2026.2 or master produces it.
- Every way the operation can end. The table had no entry for the confirm or the revert of a resize.
- Whether the service ends the operation on its own, and under which setting. Nova confirms a resize on its own only when `resize_confirm_window` is set, and its default of 0 disables that.

## Where the reading is recorded

Name the source in the mapping comment or in `docs/reference/formats/notification-mapping.md`, linked at a commit ([[upstream-source-links-are-pinned-to-a-commit]]).

A golden fixture need not come from a deployment, although the tests call it a recorded sample. The resize fixtures follow nova's source. The snapshot, backup and share fixtures are written from the services' payload builders, and a payload recorded from a deployment replaces a fixture once one is available.
