<!-- planwerk-agent: captured from b42labs/tally#250 -->

# The console signs in one operator with HTTP Basic and bcrypt

**Summary**: Every route on the console's page port needs the one operator credential, HTTP Basic against a single bcrypt line of cost 10 to 17 read at startup, so add no unauthenticated mode, second hash format or second user, and add OIDC as another `func(http.Handler) http.Handler` sign-in.

The console holds a `read_all` token and a database connection, so whoever reaches a page reads every project's costs. Until #249 the loopback bind was its only protection, and a Deployment cannot keep that. `TALLY_CONSOLE_HTTP_ADDR` still defaults to `127.0.0.1`. The process speaks plain HTTP, and TLS terminates at the Gateway as for every other service. For that reason the console sends no `Strict-Transport-Security` header: RFC 6797 section 7.2 forbids it on a plain HTTP response. The Gateway sets it for no service today.

## What was chosen

- **HTTP Basic**, settled in #248. A sign-in form with a session cookie needs server state and CSRF protection, and the read-only console has neither. The cost is that there is no sign-out.
- **One entry.** #248 settles one shared operator access. One entry needs no lookup table and no decoy comparison for unknown names. A second entry is refused at startup.
- **bcrypt only.** Do not replace the parser with `github.com/tg123/go-htpasswd`, which the OTLP receivers use. Its `DefaultSystems` ends in `AcceptPlain`, which accepts anything, so a mistyped hash would become a password.
- **Cost 10 to 17.** Review added the floor, because `htpasswd -nB` without `-C` writes cost 5. The ceiling is the highest cost `htpasswd -C` accepts, and it bounds the trial comparison at startup.
- **Read once at startup**, like the other file-backed secrets. Rotating the credential means a restart.

## What a change has to keep

- A startup error names the physical line number and none of the line's content, because a misconfigured line can hold a plaintext password. The `sign-in refused` log line never carries the user name that was sent, because people type passwords into that field.
- The seam is a middleware because OIDC needs redirects and a callback route, which a `check(user, password)` function cannot express. A new sign-in has to call `signin.WithOperator`, or the `request` access-log line names nobody.
- A new sign-in also reports each request it turns away, as `NewBasic` does through its `refused` callback (`Metrics.SignInRefused`). The request counter sits inside the sign-in, so a refused request appears in no other metric. Add a new reason to `signin.Reasons`: the metrics expose only those at zero from the start, and `increase()` misses the first refusal of any other. The callback is a function so that `signin` does not import the metrics library.
- `NewRouter` returns an error when `Options.SignIn` is nil. The sign-in is global middleware, so it also covers 404 and 405 answers, and `TestEveryRouteSitsBehindTheSignIn` walks the router to cover routes added later.

[[a-remembered-console-password-skips-the-bcrypt-queue]] says how comparisons are bounded.
