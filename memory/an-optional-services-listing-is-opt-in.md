<!-- planwerk-agent: captured from b42labs/tally#295 -->

# An optional listing is off by default, and a shipped clouds file leaves its key out

**Summary**: Switch a listing that a cloud may not run or permit on per cloud with a boolean `include_*` key of `adapter_config` that is false by default, and write a newly added key in a shipped or sample clouds file only where the cloud needs it, never as `false`, because an earlier Reporting API refuses the unknown key and fails every sync of a cloud that sets it.

## Off by default

A cloud without the service would fail to enumerate the type on every sync, and a run with any error ends `failed`. `include_octavia` and `include_manila` are off for that reason. `include_rgw` is off for that reason too, and its listing also needs `rgw_admin` in the clouds.yaml entry. `include_baremetal` is off because its listing asks more of nova than the instance listing does: compute microversion 2.61, and a credential that nova shows the flavor extra specs to.

## Parsing

`parseConfig` in `internal/reporting/reconciliation/adapters/openstack.go` refuses an `adapter_config` key it does not know, so a misspelled `include_octavia` cannot silently narrow a sync. A misspelled key outside `adapter_config` is ignored, because `LoadConfig` decodes the file with `yaml.Unmarshal`, which skips unknown keys ([[operator-files-are-never-partly-read]]).

## Left out, not set to false

A release from before a key refuses a file that holds it, whatever the key's value. A shipped or sample clouds file therefore leaves a new key out unless its cloud needs the key, and never writes it as `false`. An operator who has set a new key removes it before a rollback to a release without it.

The prod overlay first shipped `include_manila: false`. On the release that shipped it the line did nothing, and it broke a rollback. The #325 review removed it from the overlay and from the sample in `docs/how-to/cluster/deploy-the-collecting-stack.md`. The header comment of `deploy/kubernetes/overlays/prod/reconciliation/clouds-config.yaml` says when to add each key. The `include_octavia: false` line there predates this rule and stays.

A new listing that requests a new path also needs an access rule ([[each-request-of-a-sync-gets-its-own-access-rule]]).
