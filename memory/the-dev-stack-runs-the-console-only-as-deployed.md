<!-- planwerk-agent: captured from b42labs/tally#253 -->

# The dev stack runs the console only as the Deployment a release ships

**Summary**: Run the console in the dev stack only as Deployment `console`, so add no `make` target that runs it outside the cluster, and keep the closing step of `make demo` to printing the console's address and the development credential.

`make demo` shows what a release ships: the same Deployment, the same Gateway route with its rate limit and the same htpasswd Secret, signed in to the way an operator signs in. Until #253 the target ended in `make console`, a foreground `go run ./cmd/tally-console` on `127.0.0.1`. Once #252 had put the console into the cluster, that was a second console that no installation runs. It held the prompt, and each run left one more `read_all` row in `api_tokens`. #248 decided to remove it.

## What was rejected

- A stub `console` target that prints where the console went. It would keep a row in the handbook's table of make targets.
- Another way to run the console outside a cluster, such as a `go run` recipe or a port-forward target. `make dev` rebuilds the deployed console through Tilt.
- A request to the console at the end of the demo. `make up` already waits for the console's rollout.

## What a change has to keep

- The steps that publish, register, bill and correct the month stay in `demo`. Only its closing block concerns the console.
- The demo reaches the console through its URL only. Its own steps issue no token, write no environment for the console, start no process and send it no request. The console's token comes from the `make up` that `demo` runs first, which issues it only while its Secret is absent ([[tokens-the-database-issues-are-secrets-the-operator-creates]]). The console keeps running across repeated demos until `make down`.
- The bcrypt line of the development credential has one copy, the `tally-console-auth` literal in the dev overlay. The `up` and `demo` recipes print the password and the URL, and `TestTheDevCredentialSignsIn` holds both recipes to them.

The cost is that the dev console answers over HTTPS under the dev CA, so a browser warns first. `make console` served plain HTTP on the loopback address.
