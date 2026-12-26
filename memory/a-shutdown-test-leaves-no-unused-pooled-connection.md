<!-- planwerk-agent: captured from b42labs/tally#250 -->

# A test that times a server's shutdown leaves no unused connection behind

**Summary**: A test that bounds how long a Tally server takes to shut down either turns keep-alives off or reads every response body to its end before closing it, so the client never pools a connection that carried no request.

An HTTP transport that reuses connections can pool one that no request ran on, when a dial and a freed idle connection race. `net/http` holds `Server.Shutdown` for five seconds over such a connection. The shutdown assertions allow five seconds, so a pooled connection makes them fail at random.

A green local run proves little. Before the fix, the collector's probe test (`TestRunServesTheProbes`) failed 3 times in 1,500 runs on Linux with two CPUs, and not once in 5,300 runs on macOS.

`cmd/tally-reporting/main_test.go` and `cmd/tally-openstack-collector/main_test.go` each send every request through one shared `testClient` with keep-alives off. A new server test of these two uses that form.

`cmd/tally-console/main_test.go` keeps keep-alives on in its request helpers (`fetch`, `fetchHeaders`, `assertAnswersOn`, `waitForStylesheet`), and each reads the response body to its end before it closes the body. The `net/http` documentation for `Response.Body` says that a body which is not both read to EOF and closed may stop the transport from reusing its connection, which is why the reads come first. The one client in that file with keep-alives off is the one in `failsToShutDown`, which sends a single request. A new console test reads each body to its end in the same way.

The collector's fix changed only the test file. It left `run()` and the five-second allowance as they were.
