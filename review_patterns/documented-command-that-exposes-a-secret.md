<!-- planwerk-agent: captured from b42labs/tally#159 -->

# Review Pattern: Documented Command That Exposes a Secret

**Review-Area**: security
**Detection-Hint**: A how-to guide, tutorial or script block that passes a password as a command argument or inside a connection URI on the command line, redirects a token, key or database dump into a file, hashes a password without naming a cost, or prints a configuration section, file or environment that holds a credential
**Severity**: WARNING
**Category**: security
**Applies-When**: A change adds or edits a shell command, in the docs or in a script, that takes, produces, prints or stores a credential or a copy of a database
**Sources**: b42labs/tally#108, b42labs/tally#159

## What to check

- Is a password an argument? `htpasswd -b`, or a `psql` or `pg_dump` URI with a password, puts it in the shell history, in `ps` output and in `/proc/<pid>/cmdline`. Let the tool prompt (`htpasswd -nBC 12 <user>`), use a password-free URI with `~/.pgpass` at mode `0600`, or let the tool read it from the environment, as the `tally-*` CLIs do.
- What mode does a new file get? A redirection creates it under the shell's umask, `0022` on a stock installation, so every account can read it. Wrap the command in `(umask 077; ...)`.
- Can the file already exist? A umask applies only when a file is created, and a redirection keeps the mode of an existing one. For a path that is reused, such as a reissued token, run `install -m 600 /dev/null <path>` first.
- Is a database dump handled like a secret? It is a full copy of the billing data it was taken from.
- Does a password hash name its cost? `htpasswd -B` alone uses bcrypt cost 5. The guides use `-C 12`.
- Does a read-back print a secret beside the lines it is meant to check? An oslo section such as `[oslo_messaging_notifications]` holds `transport_url` with the broker password. Filter that member out (`| grep -v '^transport_url'`), leave it out of the sample output and say why.

## Why it matters

An operator copies the command into a production shell, so a mistake in a guide repeats on every deployment. Review of one change found an ingest token written world-readable, then a first fix that left a reissued token at the old mode. It also found dumps of billing databases at `0644`, database passwords on `pg_dump` and `psql` command lines, an OTLP password on the `htpasswd` command line and a hash at the default cost. Review of the Kolla steps found a verification command that printed the broker password to the terminal of whoever followed the guide.
