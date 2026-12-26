<!-- planwerk-agent: captured from b42labs/tally#168 -->

# Roadmap designs are not rewritten, but a line a change makes wrong is edited

**Summary**: Do not restructure `roadmap/` or rewrite its designs to match the build, but when your change moves or repins something a roadmap line states (a version, a path, a library, a contract), edit that line in the same change.

The phase documents and `roadmap/00-conventions.md` are what the code was generated from. `roadmap/README.md` says not to restructure them beyond a status line per work package, and decision D2 of #104 keeps them in `roadmap/`. The explanation pages under `docs/explanation/` say what runs today. Re-pointing a citation when its target moves is done too, as #106 did for the old README.

## Lines that are edited

`roadmap/00-conventions.md` opens with "If code and this document disagree, the code is wrong", so a change that departs from it on purpose edits it. #168 changed the TimescaleDB image there and in the Phase 1 document, moved the GatewayClass to `components/envoy-gateway/`, and added `components/` to the layout tree. Later changes added the XLSX library to the stack table, added `application` to the payload envelope and the timeline, and changed the role of the rejected-events route from `admin` to `read_all`.

## Older differences remain

A roadmap statement can still be behind the code. Decision D6 of the Phase 1 roadmap names `TALLY_CLOUDS_CONFIG`, and the Reporting API reads `TALLY_REPORTING_CLOUDS_CONFIG`. WP 5.3 of the Phase 5 roadmap spells an adjustment member with `_eur`, and the shipped members have no suffix ([[statement-document-types-only-grow]]). A difference you find is not by itself a bug in the code ([[service-settings-carry-the-service-prefix]]).

This does not waive the guardrails in `roadmap/00-conventions.md`, such as decimal money and append-only events. `roadmap/README.md` says that a guardrail wins over a work package that conflicts with it, and that the conflict is raised rather than resolved silently.
