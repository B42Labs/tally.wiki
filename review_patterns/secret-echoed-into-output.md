<!-- planwerk-agent: captured from b42labs/tally#67 -->

# Review Pattern: Secret Echoed Into a Log or Output

**Review-Area**: security
**Detection-Hint**: A wrapped or logged error from parsing a URL or connection string that carries a password; an error from `http.Client.Do` wrapped or logged for a request whose URL can carry a token as its user or a key in its query; a raw message or body that is printed or logged; redaction by pattern over a nested or non-JSON encoding; an internal error written into the answer of an unauthenticated route
**Severity**: CRITICAL
**Category**: security
**Applies-When**: A change logs or prints an error, a body or a payload that can carry a credential, or edits redaction
**Sources**: b42labs/tally#9, b42labs/tally#22, b42labs/tally#67

## What to check

- Does the error quote its input? A `net/url` parse error contains the whole URL, password included. Parse first, discard that error and name the variable to fix.
- Does a transport error reach a message? The `*url.Error` from `http.Client.Do` masks only the password half of the userinfo. A token as the user and an API key in the query survive in it, even beside a URL the code redacted itself. Unwrap it with `errors.As` and wrap its cause.
- Does the redaction cover every place a URL carries a credential? `url.URL.Redacted` replaces the password alone. Replace the whole userinfo and drop the query and the fragment.
- Can configuration refuse the shape? Where the credential has its own variables, refuse an endpoint URL with userinfo, a query or a fragment, and name the variable without quoting its value.
- Does the redaction see the layer the secret is in? `oslo.message` is JSON inside a string, so a pattern over the outer bytes matches nothing. Unwrap, then redact.
- What happens to bytes the redaction cannot read, such as msgpack or half a document? Describe them by their size and do not print them.
- Does redaction run before truncation?
- Are member names matched by fragment (`password`, `token`), so that `_context_auth_token` and `_context_password` both match? A list of exact names misses every spelling it does not contain.
- Does an unauthenticated route answer a generic body and log the cause?
- Does a test feed the real wire encoding and assert that the secret is absent from the output? For a client, does it cover a failure with no answer, such as a closed port, as well as a refusal status?

## Why it matters

The output is a log that is collected or a file an operator keeps, so a credential written there leaves the process that wrote it. Review found the broker password reaching the reconnect log, `--dump` printing a Keystone token verbatim, a redaction that matched nothing because the quotes were escaped, and non-JSON bodies bypassing the fixed redaction. On the simulator's OTLP push it found the endpoint's userinfo in every push error, then a token in the user and a key in the query surviving the first fix, then the transport error printing the raw URL beside the redacted one.
