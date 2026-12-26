<!-- planwerk-agent: captured from b42labs/tally#161 -->

# The dump withholds values by fragments of their member names

**Summary**: `tally-openstack-collector --dump` withholds the value of every member whose name contains `password`, `token`, `secret` or `connection_info`, and has no setting to widen or switch off that rule.

The rule is written once, as `secretNameParts` and `secretMember` in `internal/providers/openstack/osloamqp.go`. `redactValue` applies it to the payload of a delivery that parses, and `redactJSON` applies it to the preview of a delivery the parser refuses. Anything else the dump prints from a delivery has to pass through one of the two.

## Why fragments

Nova's `scheduler.select_destinations` notifications carry a Keystone token in the request context. Cinder's `volume.attach` and `volume.detach` notifications carry `connection_info`, which names the Ceph monitors, the user and the secret UUID.

Issue #161 asked for three exact names. The author chose fragments because services name the same credential differently (`auth_token`, `_context_auth_token`, `auth_password`), and the dump runs against deployments whose payloads nobody has seen. The rule reads the member name alone, so a matching member is withheld whole, in any letter case and at any depth, whatever value it holds. The rule over-redacts by design: a member whose name contains a fragment is withheld whether or not it is a credential.

## What the comparison keeps

In the golden notifications, the mapping table reads no member the rule matches. `TestRedactionLeavesWhatTheMappingReads` checks this for each recorded sample, so the comparison the dump exists for loses nothing there. The test sees the mapping only through those samples.

## What was not taken

- An operator-set list of further names. A variable would add a gate, a reference row and a generated table for a need nobody has reported.
- A flag that prints the payload unredacted. No comparison against the mapping needs a redacted member.
- Removing project ids, user ids, host names and addresses. The operator compares those.
- Widening the fragments toward the key list that oslo.utils masks by. Review raised it and the rule stayed at four: candidate fragments over-match, and `_pass` matches `pci_passthrough:alias`.

## What stays in the file

The rule does not find a credential under a name that matches none of the four fragments, or one inside a string value such as a URL. Project ids, user ids, host names and addresses are printed as they arrived. The file therefore stays sensitive: the guide keeps it off tickets and ends with `rm dump.jsonl`.

## Unreadable bodies

A body that is not JSON is reported by its size, and so is an envelope whose `oslo.message` is a string of something other than one JSON document. Those bytes have no member names the rule can read. The preview is cut at 512 bytes after redaction, so a value that crosses that bound never prints in part.

The collecting mode is not redacted, because it logs the parse error and never the body.
