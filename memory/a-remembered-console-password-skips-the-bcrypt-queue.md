<!-- planwerk-agent: captured from b42labs/tally#252 -->

# A remembered console password skips the bcrypt queue

**Summary**: The last verified console password is answered from a keyed digest with no bcrypt comparison while every other comparison waits in a bounded queue, which leaves a 200-versus-503 password oracle open while the queue is full, and the Gateway's limit of 10 requests a second per client address narrows that oracle without closing it.

HTTP Basic sends the credential with every request, and a page is two requests. One bcrypt comparison at cost 12 took 182 ms of CPU on the development machine, and 46 ms at cost 10. `signin.Basic` therefore stores an HMAC-SHA-256 of the verified password, keyed with 32 random bytes drawn at startup, and never the password. A request whose user name and password match that digest is served with no comparison and no queue slot.

Every other comparison is bounded:

- Two comparisons run at once, which caps the CPU that wrong guesses spend.
- 32 requests may wait for or be inside a comparison, which caps the memory they hold.
- A request waits at most 5 seconds for a slot. At cost 12 the wait plus one comparison fits the 10 second shutdown budget. At cost 17 an estimate scaled from the cost-12 figure does not fit, and cost 17 was not measured.
- A request past a limit gets 503 with `Retry-After` and no `WWW-Authenticate` challenge.
- The `sign-in busy` line is written at most once per 10 seconds and counts the busy answers since the last line. No comparison paces those answers, so the interval is what limits the log.

A first sign-in during a flood gets 503, since nothing is remembered after a restart.

## The oracle that stays

With the queue full, a right guess for the remembered password gets 200 and a wrong guess gets 503, and neither costs a comparison. A client needs a sign-in since the last start, the user name, a weak password and network reach. The prod overlay publishes the console on a public hostname, so network reach means the internet. The fast path is what keeps a signed-in operator from waiting behind a flood of guesses.

Four fixes are open, and each carries a constraint that a later change has to respect:

- A session cookie. HTTP Basic is settled in #248, and a cookie needs server state and CSRF protection that the console does not have. A client without cookies, such as `curl -u`, would pay bcrypt on every request.
- Queueing the remembered password like the others. A right guess would then wait like a wrong one, so a flood holds up a signed-in operator. `TestRequireCapsTheComparisons` pins that a remembered credential is served while both slots are held.
- Holding over-limit requests instead of answering 503. That removes the bound on the memory they hold. A right guess still answers at once, so response time still tells a right guess from a wrong one.
- A source-address allowlist (`SecurityPolicy`) on HTTPRoute `console`. It changes who can reach the console, and review of #252 left that to the author.

## The limit at the Gateway

`deploy/kubernetes/components/envoy-gateway/console-rate-limit.yaml` limits HTTPRoute `console` to 10 requests a second per client address, with the same two local rules as the OTLP limit. The author chose the figure in #252. A request over it gets 429 from the proxy and never reaches the sign-in.

The limit leaves little margin. At cost 12, 32 waiting requests clear in about three seconds, which is about 10 comparisons a second. A `Local` limit counts per proxy replica, and neither overlay sets a replica count for the proxy. The figures here therefore assume one proxy pod. With one pod, one address at the limit can take nearly all of the sign-in's capacity, and two addresses send more than it can compare, which fills the queue. With N pods, one address can send up to N times 10 requests a second, and the margin shrinks by the same factor. Review of #252 raised this and the figure stayed at 10.

Guessing spread over many addresses also stays open, as [[otlp-receivers-take-basic-auth]] records for OTLP. A cluster behind another Gateway API implementation has to supply the limit itself ([[dev-runs-the-production-kustomize-base]]).
