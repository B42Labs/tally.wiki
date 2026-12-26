<!-- planwerk-agent: captured from b42labs/tally#186 -->

# Upgrade requirements go in the how-to and the pull request, and are met before the install

**Summary**: State what an upgrade requires as a "Coming from vX.Y.Z" step in the Debian page's upgrade section and in the pull request description, and put any setting the new binary needs into `/etc/default/tally-openstack-collector` before `apt install`.

## Where a requirement is stated

The repository keeps no changelog, and `.github/workflows/release.yaml` creates the release notes with `--generate-notes`. Those notes list each pull request by title and link, so a release reader reaches the requirement through the pull request description. An operator finds it under "Upgrade, remove and purge" in `docs/how-to/openstack/install-the-debian-package.md`, ahead of the install step. For v0.2.0 that section has two such steps: the changed default of `TALLY_OSC_EXCHANGES` and the queue type default.

## Why the setting comes first

The package neither stops nor restarts the service (see [[the-collector-package-starts-nothing-and-keeps-the-outbox]]), but the old process may not survive the install. Ubuntu's needrestart restarts the service at the end of the `apt` run. A crash restarts the unit under `Restart=on-failure`, and a reboot starts it when it is enabled, which the install step does. Each of these starts the new binary without any operator step.

A procedure that relies on the old binary staying in memory therefore fails. In an Ubuntu 24.04 container, the `apt` run restarted the service, and the new binary met the old queue, got a 406 and consumed nothing.

The older release ignores a variable it does not know, so the operator can add a compatibility line beforehand, and the conffile keeps it. Work that needs the old behaviour, such as draining a classic queue, then runs on the new binary with that line. The line comes out afterwards.

## Taking a setting out again

systemd reads the value from an `EnvironmentFile` line that has quotes, leading or trailing blanks, blanks around `=` or a CRLF ending. A `sed` that matches only the exact line exits 0 and leaves such a line in place. Delete by variable name (`/^[[:space:]]*NAME[[:space:]]*=/d`), then read back the result the step was for, such as the queue type. This pattern was checked on systemd 255.4 against those spellings.

## Conffile questions on a changed default file

`packaging/tally-openstack-collector.default` is a conffile. A release that changes it makes dpkg ask its conffile question on upgrade, for every install whose copy the operator has edited. The default answer keeps the edited file and writes the new one beside it as `.dpkg-dist`. A non-interactive `apt-get` without `--force-confold` fails at that question. The pull request description of such a release states this, as it does any other upgrade requirement.
