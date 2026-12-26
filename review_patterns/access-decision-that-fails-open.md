<!-- planwerk-agent: captured from b42labs/tally#3 -->

# Review Pattern: Access Decision That Fails Open

**Review-Area**: security
**Detection-Hint**: A `switch`, `if` or lookup on a role, route, security scheme or scope where the unlisted or zero value grants access; an empty value that can mean both "no filter" and "nothing allowed"; a no-op authentication function in a request validator
**Severity**: CRITICAL
**Category**: security
**Applies-When**: A change adds or edits authentication, authorization or tenant-scoping code, or declares a security requirement on an API operation
**Sources**: b42labs/tally#3, b42labs/tally#16

## What to check

- Is access granted by an allow-list? A test for the one restricted value (`if role == project { filter }`) gives full access to every other value, including `""` and a value that a newer build writes.
- Can the code tell "unrestricted" apart from "restricted to nothing"? A principal with no permitted objects must not produce the value that means "no filter".
- What happens to a route, scheme or role that nobody registered? The code should refuse it, and a test should show that.
- Does code check every declared security requirement? A validator hook that accepts everything serves a secured operation unchecked.
- Does the database refuse the ambiguous row, such as a scoped token with an empty scope?

## Why it matters

The failure is silent. Tests that use known roles pass, and the first caller with an unexpected value can read another tenant's data. Review found three cases in one change: a no-op authentication function in the contract validator, a scope result in which "everything" and "nothing" looked alike, and a role check that named only the restricted role.
