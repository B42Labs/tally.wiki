<!-- planwerk-agent: captured from b42labs/tally#143 -->

# The collector package starts nothing on install and keeps the outbox on purge

**Summary**: Installing the collector's Debian package neither enables nor starts the service, and no maintainer script may delete `/var/lib/tally/collector/outbox.db`, not even on `apt purge`.

## Install and upgrade

A fresh install has no broker URL, no token and no cloud. The collector refuses that configuration before it listens, so an auto-started unit would flap under `Restart=on-failure`. The operator configures first and then runs `systemctl enable --now`.

The package does not stop or restart the service on an upgrade. `preremove.sh` stops and disables the unit on `remove` only. dpkg also runs that script on an upgrade, and stopping there would take the sender away from an outbox it is draining. The operator restarts after the upgrade, although Ubuntu's needrestart restarts the service on its own at the end of the `apt` run.

## Remove and purge

Between the acknowledgement on the bus and the delivery to the Reporting API, an event lives in the outbox and nowhere else (see [[collector-deletes-an-event-only-after-a-200]]). A purge that deleted the file would destroy usage with no other copy, including for an operator who purges in order to reinstall.

`postremove.sh` therefore runs no `rm`. On purge it drops `/etc/tally` with `rmdir`, which fails while another package's files are in there, and prints that it kept the outbox. dpkg deletes the two credential conffiles itself. The `tally` user and group stay as well: an orphaned system account is harmless, it may still own files, and a later Tally package uses it.

## What checks it

`TestPurgeKeepsTheOutbox` in `packaging/packaging_test.go` reads `postremove.sh` alone, so a deletion from another script gets past it, as does one that uses another command than `rm`. The `package` step of the `ci` job covers the purge on a real host: it checks that the installed unit is disabled, creates an outbox file, purges the package and checks that the file is still there.
