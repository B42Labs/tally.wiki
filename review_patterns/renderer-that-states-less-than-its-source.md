<!-- planwerk-agent: captured from b42labs/tally#107 -->

# Review Pattern: Renderer That States Less Than Its Source

**Review-Area**: documentation
**Detection-Hint**: Code that renders a schema, API description, manifest, dashboard or metrics registry into a page or table by reading a subset of its fields; a decode that ignores unknown members; an accept list or guard that covers one field, position or shape while the output covers more; a freshness test that compares a page with the same renderer's output
**Severity**: WARNING
**Category**: correctness
**Applies-When**: A change adds or edits a documentation generator or one of its renderers, or adds a keyword, field or structural shape to a source that such a generator reads
**Sources**: b42labs/tally#107

## What to check

- For each keyword or member the diff adds to a source, does the renderer write it or fail? Read the generated row against the source.
- Is the accept set as narrow as the output? A keyword accepted anywhere but written in one position still drops out elsewhere.
- Does a guard on the output cover every string the renderer emits, and every character that breaks it (backtick, template braces, line break)?
- Is an absent member read as the format defines it? An OpenAPI operation without `security` inherits the document's, parameters can sit on the path item, and a response without JSON content can still have a body.
- Does an exclusive bound read differently from an inclusive one?
- Does each refusal have a test input that must fail?

## Why it matters

A reader takes a generated table as the whole contract, and a freshness test agrees with a wrong page because both come from one renderer. Reviews of one change found response headers, parameter defaults and bounds missing from an API page, and `text/plain` responses shown as having no body. They also found code that would have shown inherited security as "No credential", a guard over one of the six dashboard fields it needed to cover, and an exclusive bound printed as inclusive. A schema renderer dropped `not`, and it took three rounds of fixes to stop it accepting shapes it never wrote.
