<!-- planwerk-agent: captured from b42labs/tally#251 -->

# A database reader is a group role from a migration and a login role from outside the chain

**Summary**: Give a reader of a Tally database a `NOLOGIN` group role that a migration creates and grants `SELECT` table by table, keep the login role and its password out of the chain, and have a new such migration read `pg_roles` before it runs `CREATE ROLE`.

| Group role | Created by | Login role and who creates it |
| --- | --- | --- |
| `tally_engine_reader` (Reporting database) | reporting migration 0008 | `tally_engine`: the initdb script in the dev stack, otherwise the deployment |
| `tally_console_reader` (engine database) | engine migration 3 | `tally_console`: `tally-engine ensure-console-role` |
| `tally_reporting_reader` (engine database) | engine migration 4 | `tally_reporting`: `tally-engine ensure-reporting-role` |

A grant names each table. The engine's reader of the Reporting database gets `events`, `current_resources`, `projects` and `project_relations`. Do not grant it `goose_db_version`, or any table that carries credentials, tokens, or the audit log. A read of another table needs its own grant in a later migration.

A password written in a migration would travel in every image built from the tree and be the same in every deployment. For the engine database, a step on every deploy creates the login role ([[engine-database-logins-are-set-on-every-deploy]]). For the Reporting database, the deployment creates its own: `CREATE ROLE <user> LOGIN PASSWORD '...'; GRANT tally_engine_reader TO <user>;`. The dev stack creates the group role and `tally_engine` before the chain runs, with the initdb script `02-create-engine-reader.sh`, which reads the password from the `tally-db` secret. The script runs against an empty data directory alone.

## Creating the role

Roles live in the server, and goose's advisory lock is per database. A chain against another database on the same server can create the role at the same moment. So Up treats `duplicate_object` and `unique_violation` as success. `CREATE ROLE` raises the first when it finds the name, and a session that passed that lookup reaches the unique index over `pg_authid` and gets the second.

`CREATE ROLE` checks `CREATEROLE` before it looks up the name. A migrating role without `CREATEROLE` therefore fails even when the role exists. Engine migrations 3 and 4 read `pg_roles` first and run `CREATE ROLE` only when the role is missing, so a role created beforehand lets such a migrating role through. The two error handlers stay for the race. Copy this shape.

Reporting migration 0008 still runs `CREATE ROLE` unconditionally. Its hint says to run `CREATE ROLE tally_engine_reader NOLOGIN` beforehand, and that does not help: the migrating role needs `CREATEROLE` whether or not the role exists. Issue #251 found this and left the released migration unchanged.

## Rollback

Down revokes the grants and keeps the role, because another database on the same server may hold memberships in it. The revoke runs only while `pg_roles` still holds the role.

The engine's reader-role test proves that the grant on `events` reaches the hypertable's chunks. The same test shows the role refused an `INSERT` into `events` and a `SELECT` on `api_tokens`.
