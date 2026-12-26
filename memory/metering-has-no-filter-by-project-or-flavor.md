<!-- planwerk-agent: captured from b42labs/tally#164 -->

# Metering has no filter by project or flavor

**Summary**: Add no filter by project or flavor to the collector, the reconciliation adapter or the engine, and keep what a service builds in its own project, such as octavia's amphorae and their boot volumes, off invoices with a relation on that project.

## What gets metered

Octavia's amphora provider boots every amphora as a nova instance in its own service project (`service` on Kolla). With a volume driver other than the default, it also creates a cinder boot volume for each amphora. The collector books both in that project, under the project the notification payload names. A sync books the same, because the adapter lists the instances and volumes of all projects. Without a relation on that project, a billing run rates these resources on a statement for a project no customer owns.

## Why there is no filter

Metering records what the cloud holds, and the prices and relations decide what is billed. An exclusion setting was considered and rejected in favor of documentation alone.

- A filter in the collector alone does not hold. The next sync observes the instance, finds no live row for it and books a create.
- A filter in both the collector and the adapter needs two settings that agree, and no sync books a resource that both of them hide.
- A filter by flavor catches the amphora instances and misses their boot volumes, because a volume carries no flavor.

Amphorae are not billed under the load balancer's project either. The registry relates projects, not resources, and the service project holds the amphorae of every customer. A customer pays for a load balancer through the price of the resource type `loadbalancer` in the pricing version the run uses.

## How an operator keeps the project off invoices

Two existing relations keep the service project's costs off what a customer is invoiced. Neither needs a filter. The first follows the modeling in [[discount-rates-are-stored-never-derived-from-usage]], and the second follows the attribution rules in [[project-relations-are-temporal-and-attribution-exclusive]].

- A `member_of` relation from the registered service project to a meta-project that carries a `project_discount` of rate `"1"` and scope `all`. The line items stay on the statement, and its total is 0.00.
- An `infrastructure_tenant` relation from the operator's project that pays to the registered service project. The service project's costs then appear as `related_costs` on the payer's statement, and the service project has no statement of its own.

The two do not combine. An attributed project has no statement of its own, so a discount on its membership reaches nothing.

Registering the service project without a relation leaves its bill as it was. An unregistered project is billed standalone too, and the run names it in `runs.stats.unregistered_projects` ([[statements-are-keyed-by-statements-key]]).

The steps are in `docs/how-to/openstack/zero-rate-a-service-project.md`. The section "Resources a service creates for itself" in `docs/explanation/project-registry-relations-and-attribution.md` explains the behavior to readers of the site.
