<!-- planwerk-agent: captured from b42labs/tally#248 -->

# Engine database logins are set by a tally-engine step on every deploy

**Summary**: Set the password of each login role that reads the engine database (`tally_console`, `tally_reporting`) with an idempotent `tally-engine ensure-*-role` step that Job `tally-migrate` runs on every deploy from a Secret of that role's own, not with an initdb script or SQL an operator runs by hand.

| Step | Login role | Member of | Secret |
| --- | --- | --- | --- |
| `tally-engine ensure-console-role` | `tally_console` | `tally_console_reader` | `tally-console-db` |
| `tally-engine ensure-reporting-role` | `tally_reporting` | `tally_reporting_reader` | `tally-reporting-engine-db` |

Each step creates its login role as a member of the group role, or sets its password when the role already exists, and prints which one it did. Both go through `ensureLoginRole` in `internal/engine/store/loginrole.go`, so they check, refuse and set the same things. Job `tally-migrate` runs them after both migration chains, as the init container `reporting-role` and the container `console-role`. `make migrate` runs them too.

## Why a step on every deploy

An initdb script runs only against an empty data directory, so it never reaches an installation that already runs. One step serves a fresh volume and an existing one alike. Every run sets the password, so the Secret decides it: a changed Secret and `make prod-up` rotate the password, and a password set by hand is overwritten by the next deploy.

## Why a Secret of its own

TimescaleDB mounts `tally-db`, and a change to that Secret restarts the database. Each role's password therefore lives in a Secret of its own, so a rotation does not restart TimescaleDB.

## Why the step sends a verifier

With `log_statement=ddl` the server logs `ALTER ROLE ... PASSWORD '<cleartext>'` as it was sent (probed on `timescale/timescaledb:2.30.2-pg16`). `tally-engine` sends a SCRAM-SHA-256 verifier instead, so the cleartext never leaves the process. `ValidateConsoleRole` and `ValidateReportingRole` hold the password to printable ASCII without spaces, which lets the verifier skip SASLprep. `ensureLoginRole` itself checks only that the password is not empty.

## An existing role is not taken on trust

`CREATE ROLE` reporting that the name exists says nothing about what the role holds. Before it sets the password, the step refuses a role that holds more than the step and its migration give it: an attribute such as `SUPERUSER`, a membership, another member, an `ADMIN OPTION` grant on either role, or an owned object in any database. Two consequences follow:

- Do not grant `tally_console_reader` or `tally_reporting_reader` to another login. The next run of the step fails. Another consumer of the engine database needs its own group role and login.
- The connection has to be a superuser, or hold `CREATEROLE` and `ADMIN OPTION` on both roles of the step (PostgreSQL 16).

## The password is in the prod Secret file twice

The step reads `password`, and the service connects with `db-url`. A `db-url` with another password applies without an error: the console stays ready and answers 503 on its engine pages, and the Reporting API stays ready and answers 500 on rated cost. `make prod-up` therefore refuses a `db-url` that is not `postgres://<role>:<password>@...` (or `postgresql://`) with the value of `password`, and a password with a character a URL would have to encode.

## A new login role

- Its group role comes from a migration ([[read-only-database-access-goes-through-a-group-role]]).
- It gets an `Ensure...Role` method over `ensureLoginRole`, a subcommand and a password gate.
- It gets a container in Job `tally-migrate` with a Secret of its own, and a line in `make migrate`.
- Its Secret gets a generator in the dev overlay, an example file in the prod overlay, and an entry in the `db-url` check of `make prod-up`.

## Left open

The role names are fixed and roles are server-wide, so two engine databases on one PostgreSQL server share each login role and its password, and a deploy of one overwrites the other's. Migrations 3, 4, 6, 7, 8 and 9 grant `SELECT` to a group role before this step can refuse the group role: migration 3 to `tally_console_reader`, and migrations 4, 6, 7, 8 and 9 to `tally_reporting_reader`. Both are open.
