<!-- planwerk-agent: captured from b42labs/tally#143 -->

# Packaged Tally services share the `tally` account, and their secrets ship as empty files

**Summary**: Name a packaged service's user, group and credential directory `tally`, ship each credential as an empty `0640 root:tally` conffile read through a `*_FILE` variable, and repeat every `tally` ownership from `nfpm.yaml` in `postinstall.sh`.

## Names

The package, the unit, the environment file and the state directory carry the collector's name, because they belong to it alone. The user, the group and `/etc/tally` carry the shared name `tally`, so that a later package for another Tally service runs as the same account beside this one.

## Credentials

`/etc/default/tally-openstack-collector` is `0644` and holds no credential. It sets `TALLY_OSC_AMQP_URL_FILE` and `TALLY_OSC_TOKEN_FILE` and leaves out `TALLY_OSC_AMQP_URL` and `TALLY_OSC_TOKEN`, because the collector refuses to start with both forms of a secret set.

The package ships the two credential files empty instead of leaving the operator to create them. A file made by a shell redirect on a stock install lands `0644 root:root`, where every account on the control node can read the broker password or the ingest token. An empty file also makes the first start fail with a message that names the file to fill.

systemd reads neither file. The collector opens them itself while running as `tally`, so the group bit is what lets it read them.

## Ownership

dpkg resolves owner names when it unpacks the archive, before `postinstall.sh` has created `tally`, so on a fresh install the shipped paths land `root:root`. `postinstall.sh` names each path and applies its owner and mode again.

A new path in `nfpm.yaml` that belongs to `tally` therefore needs a line in `postinstall.sh`. A missing line can go unnoticed: `packaging/packaging_test.go` checks the owners in `nfpm.yaml` and reads nothing in `postinstall.sh`, and the `package` step of the `ci` job checks ownership only on the state directory and `/etc/tally/ingest-token`.
