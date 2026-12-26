<!-- planwerk-agent: captured from b42labs/tally#303 -->

# A seed migration leaves an operator's size schema alone

**Summary**: A `resource_types` seed migration never overwrites a pair an operator registered, marks its document with `x-tally-seed`, and its Down deletes a row only while that row still holds the whole seeded document, so a release that adds a size member tells operators to check their own schema for the type first.

A seed inserts with `ON CONFLICT (platform, resource_type) DO NOTHING`. An operator can register a pair before the migration reaches their database, and that pair is theirs. Without the clause, the duplicate key fails the migration and rolls back the chain. Every pod of the release that needs the new schema version then stays unready until someone deletes rows by hand.

The Down deletes each seeded row by its pair and by a `size_schema` equal to the seeded document, compared as `jsonb`. A row that an operator replaced through `PUT /api/v1/resource-types/{platform}/{resource_type}` holds a different document, so the Down leaves it.

From `0006_seed_loadbalancer_type.sql` on, each seeded document carries `"x-tally-seed": <migration number>`. JSON Schema 2020-12 ignores a keyword it does not know, so the marker costs nothing at validation time. The marker keeps a schema an operator registered by hand with otherwise identical content from matching the seed. Compare the whole document and never the marker alone: `GET` returns the stored document verbatim and `PUT` stores what arrives, so an operator who fetches the seed and tightens it keeps the marker in a document that is now theirs.

The documents of `0002_seed_resource_types.sql` have no marker. For those, a hand-registered identical schema cannot be told apart from the seed, and a Down deletes it.

Strict mode (`TALLY_INGEST_REQUIRE_SIZE_SCHEMA=true`) refuses a size for a pair with no registered row. A resource type that the collector starts to report therefore needs a seed before a strict deployment ingests it. Lax mode, the default, accepts such a size unvalidated. A new migration raises `Version` in `migrations/reporting/embed.go` to its own number, because `TestVersionMatchesTheChain` fails when the two differ.

## A new member and an operator's schema

The shipped `instance` and `image` schemas admit members they do not list, so #303 added `image_id` and the image members without a migration. A schema an operator registered may set `additionalProperties: false`. The Reporting API then refuses every event and every sync correction of that type that carries a new member. Tell operators in the upgrade note to read `GET /api/v1/resource-types/{platform}/{resource_type}` and to list the member first, as the note for the image members in `docs/reference/formats/notification-mapping.md` does.
