<!-- planwerk-agent: captured from b42labs/tally#36 -->

# An explicitly empty setting means none, and an unset one means the default

**Summary**: Where a setting that has a default must be switchable off, read it with `os.LookupEnv` in `config.Load` and treat the explicitly empty value as none, because the `env` package applies the default to an empty variable as it does to an unset one.

The `env` package applies a default to a variable set to the empty string exactly as it does to an unset one, so only the raw value tells the two apart.

`TALLY_ENGINE_COUNTER_SOURCES` follows the rule. An empty value means no counter sources. An unset value keeps the default path, `/etc/tally/counter-sources.yaml`, and a path to a file that does not exist is an error when the file is read. A deployment that measures no counters sets the variable to the empty string.

`TALLY_ENGINE_ATTRIBUTING_RELATION_TYPES` reads its raw value through the same `os.LookupEnv` pattern in `internal/engine/config/config.go`.
