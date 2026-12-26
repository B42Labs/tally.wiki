<!-- planwerk-agent: captured from b42labs/tally#168 -->

# TimescaleDB runs a named release that no database's extension may exceed

**Summary**: Pin TimescaleDB to one release in the base manifest and the reporting `storetest` together, and never run an image older than the extension version a database carries, because it starts and passes both probes while every statement fails.

The base manifest named `latest-pg16` until #168. Two clusters built from one commit could run different TimescaleDB releases, the integration tests a third, and the tutorials promise pinned versions.

## Where the tag is written

The tag is in four files: `deploy/kubernetes/base/timescaledb/timescaledb.yaml`, `internal/reporting/store/storetest/storetest.go`, `roadmap/00-conventions.md` and `roadmap/01-phase-1-core-platform-openstack.md`. `TestImageIsPinnedToARelease` holds the manifest to an `X.Y.Z-pg16` tag, and `TestImageIsTheOneTheBaseDeploys` holds `storetest` to the manifest. Nothing checks the two roadmap copies. `renovate.json` names only the `ghcr.io/b42labs/**` images, so it has no rule for this tag. The comment above the manifest line says a version bump edits all four files.

The image carries no digest, for the reason in [[make-up-outlasts-image-pulls-and-is-safe-to-rerun]].

## The extension version stays where the database was created

A database keeps the extension version it was created with until `ALTER EXTENSION timescaledb UPDATE`. A newer image loads the older version: `2.30.2-pg16` ships the extension libraries from 2.13.0 on. An image older than the extension version starts, `pg_isready` exits 0, and every statement, `SELECT 1` included, fails with `could not access file "$libdir/timescaledb-<version>"`.

- No deploy step, Make target or migration runs `ALTER EXTENSION timescaledb UPDATE`. The reporting chain needs 2.13 or newer and nothing more ([[servers-run-no-ddl]]), and the update closes the way back to the older image. #168 added no upgrade procedure on purpose.
- Reverting a tag bump is safe for a database that predates the bump and was not updated. A database first created on the newer image carries the newer version and cannot go back.
- A rollout does not show a wrong image. Run a query after a downgrade.
