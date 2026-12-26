<!-- planwerk-agent: captured from b42labs/tally#29 -->

# Critical alerts are for lost billing data and carry a runbook

**Summary**: Reserve `severity: critical` for failures that stop billing data from arriving or being reconciled and for a scrape target or job that goes dark, never for a budget or cost rule, and give every critical alert a published runbook page with `## Symptom`, `## Impact on billing` and `## First checks`.

Five alerts are critical. `TallyCloudEventsSilent`, `TallySyncStale`, `TallyExporterServiceSilent` and `TallyScrapeTargetDown` are in `deploy/kubernetes/base/vmalert/rules.yaml`, and `TallyScrapeJobMissing` is in `scrape-rules.yaml`. A critical alert wakes someone, and Alertmanager repeats it every hour instead of every four (`deploy/kubernetes/base/alertmanager/config.yaml`).

The first three name a way billing data stops arriving or being reconciled while the rest of the system looks healthy. The pipeline alerts exist to reach a person while reconciliation and replay can still heal a gap.

The two scrape alerts page for any target or job a deployment scrapes, whichever service it serves. That includes the console, whose series are service metrics and carry no billing data. `TallyScrapeTargetDown` is `up == 0` over every target, and `TallyScrapeJobMissing` names the console in its absent clause. The comment above `TallyScrapeTargetDown` gives the reason: each target is one the deployment chose to scrape, so one that answers nothing is down whatever its job is called.

Budget and cost rules never page. `TallyBudgetShareCrossed`, `TallyBudgetExceeded` and `TallyCostToDateStale` are `warning`, `TallyProjectCostAnomaly` is `info`, and none carries a runbook. A budget or cost change is a question someone answers during the day.

A new critical alert needs:

- a rule in `rules.yaml`, because `scrape-rules.yaml` holds exactly one rule, which `TestScrapeRulesCarryTheAbsenceRuleAlone` pins;
- a `runbook` annotation holding `https://b42labs.github.io/tally/how-to/alerts/<Alert>`, because a notification carries the annotation as it stands;
- a page at `docs/how-to/alerts/<Alert>.md` with the three headings;
- its name in `criticalAlerts` and `alerts` in `deploy/kubernetes/base/vmalert/rules_test.go`;
- its section in `docs/reference/observability/alert-rules.md`, which `docs/reference_test.go` checks against the rules.
