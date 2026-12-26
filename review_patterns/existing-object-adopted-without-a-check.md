<!-- planwerk-agent: captured from b42labs/tally#251 -->

# Review Pattern: Existing Object Adopted Without a Check of What It Holds

**Review-Area**: security
**Detection-Hint**: A create-if-missing step that treats "already exists" (SQLSTATE `42710` or `23505`, `AlreadyExists`, `IF NOT EXISTS`) as success and then gives the object a password, grants or data, above all a database role or another object with a fixed name in a shared namespace
**Severity**: WARNING
**Category**: security
**Applies-When**: A change adds or edits a step that creates an object only when it is missing and then grants rights to it, sets its credential or writes through it
**Sources**: b42labs/tally#251

## What to check

- Does "already exists" count as "this is mine"? List what an existing object can hold that the create would not have given it: attributes, memberships, members who act as it, the right to administer it, objects it owns.
- Is the check made in both directions, what the object belongs to and who belongs to it? Is it repeated for everything the object inherits from, such as the group role behind a login role?
- Does ownership count? A role that inherits from an owner can write and drop what the owner holds, whatever the grants say.
- Does leftover state stop the adopted object from working? A role made `NOLOGIN`, with an expiry, or with a membership that does not inherit needs each set explicitly. On PostgreSQL 16 a plain re-`GRANT` keeps the old inherit option.
- Does the refusal come before the credential or grant is handed over? A grant in an earlier migration is in place before a later check can refuse.
- Is there a test for each way an existing object can hold more, and does it fail without the check?

## Why it matters

The create succeeds or is forgiven, the tests on a fresh server pass, and a credential meant to be read-only can write, or someone else can read what it reads. Review of the console's login role found this three times over: first extra attributes, memberships and administrators, then plain members of the roles and attributes on the group role, then objects either role owned. Each fix left another way in until the next round.
