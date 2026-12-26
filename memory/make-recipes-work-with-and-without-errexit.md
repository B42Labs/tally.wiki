<!-- planwerk-agent: captured from b42labs/tally#232 -->

# The Makefile has to work under make 3.81 and under GNU Make 4

**Summary**: Write the `Makefile` for both macOS's make 3.81 and the GNU Make 4 of Linux and CI: end each command whose failure must stop a recipe in `|| exit 1`, catch a status with `||` before any cleanup that has to run, and put no `#` inside `$(shell ...)`.

The `Makefile` sets `.SHELLFLAGS := -eu -o pipefail -c`, but only the newer make honours it. A recipe therefore runs under two sets of shell rules, and a line that is correct under one can be wrong under the other. The two versions also parse a `#` differently.

## Without errexit (make 3.81)

A failed command is followed by the next one, and a `for` loop reports only its last iteration's status. A failed load of the first image would be passed over, so both loops of `up` call `kind_load` with `|| exit 1`. The steps of `console_token` and `prod-up` end the same way.

## With errexit (GNU Make 4)

The shell ends at a failing command, before later lines run. A failing last command of an `&&` list ends it too, so `save && load; status=$$?; rm -rf "$$dir"` would leave the archive behind. `kind_load` writes `save && load || status=$$?` and removes the directory afterwards. A bare assignment from a failing command substitution also ends the recipe, so `check-tools` reads `kind version` and `go env GOVERSION` inside `elif` conditions.

## A `#` inside `$(shell ...)`

make 3.81 starts a comment at a `#` even inside a function call. The call is then unterminated, and every target fails with `unterminated call to function 'shell'`. GNU Make 4.3 and later read the same `#` as a literal, so CI stays green.

Escaping it inside the call gives two different commands: make 3.81 drops the backslash, and GNU Make 4.3 hands `\#` to the command as two characters. GNU and BSD sed read that as `#`, but POSIX leaves it undefined in a regular expression.

`KIND_MIN_VERSION` therefore matches the `#` of the `# kind-minimum:` line with `.`. Do not change it back to `#`. `kindMinimumRe` in `checktools_test.go` still holds `deploy/kind/kind.yaml` to the literal character. Where a command needs the character itself, define a variable as `\#` outside the call and use the variable inside; this worked under both versions before the `.` replaced it.

## Testing a recipe

Go tests run the `Makefile` against stand-in tools on `PATH`: `makefile_test.go` under `deploy/compose`, `deploy/kubernetes/overlays/dev` and `deploy/kubernetes/overlays/prod`, and `checktools_test.go` under the dev overlay. CI runs on `ubuntu-latest`, so it exercises only the GNU Make 4 side. A missing `|| exit 1` or a `#` inside `$(shell ...)` can pass there and show only under make 3.81. Run a new recipe test or `$(shell ...)` line on macOS and under GNU Make 4.
