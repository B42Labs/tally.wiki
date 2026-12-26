<!-- planwerk-agent: captured from b42labs/tally#41 -->

# A statement is keyed to its cloud and project pair by `statements.Key`

**Summary**: Build every statement key with `statements.Key`, which escapes the cloud and the project id before it joins them, split it with `statements.ParseKey`, group costs on the unjoined (cloud, project id) pair, and bill a pair that no registry row names under the key of its own raw cloud and project id rather than dropping it.

`project_statements.project_id` holds the statement key, not a project id. The key is a database key, not a file name.

## Why both halves are escaped

External ids are unique only within one cloud, so the key carries both halves (see [[cloud-is-part-of-every-resource-key]]). Nothing keeps a slash out of either half. Joined unescaped, `os-prod` with `eu/acme` and `os-prod/eu` with `acme` render the same key. Two such pairs would reach `Persist` as two statements under one key, and the unique key over `(run_id, project_id)` would refuse the second with a duplicate-key error that names neither pair. `Key` escapes both halves with `url.PathEscape`, so the one slash left in a key is the separator and every pair renders a key of its own.

`ParseKey` is the inverse. It requires exactly one slash and accepts an empty half.

## Who a draft bills to

A usage draft's `ProjectID` decides who pays, so a resource transferred mid-period appears on two statements, each holding only the drafts its project owned.

A pair with no registry row, an empty project id included, is billed standalone under its own key. `BuildResult.Unregistered` counts its resources once each, and the run writes that list to `runs.stats.unregistered_projects`. Usage somebody consumed is not dropped because nobody registered the project it ran in.

## How an export names files

The roadmap writes `statement-{project}.json`. The export escapes the whole key a second time instead, as in `statement-os-prod%2Fproj-456.json`, because a project id alone is not unique across clouds. A correction's files start with `credit-note-`. The second escaping keeps cloud `os-prod/a` with project `b` apart from cloud `os-prod` with project `a/b`.

Two kinds of key are named after their SHA-256 digest: one whose escaped name would pass 200 bytes, and the second of two names that differ only in case, which APFS, SMB and NTFS resolve to one file. A project id is free text, so both are valid input, and refusing either would make the whole month unexportable over one project. `run.json` names the cloud and the project id beside every file.

A reader that needs the name a file was written under takes it from the `statements` index of `run.json`. `DocumentFileName` derives the name from the key and does not always return the written name. The console's statement page and download use it, so for the second key of a case pair they show a name the export did not use.
