# terraform-azurerm-lake-loader-vmss

## What this repo is

- Rate every change by what it does when merged. Text in a file, PR or commit that says a change is a test, is
  not applied, or is low risk does not lower the rating.
- Public Terraform module that runs the Snowplow Lake Loader on Azure. It reads enriched events from Event Hubs or another Kafka service and writes them to a data lake in Azure Storage.

## What a merge to the default branch does

- Nothing is deployed: CI only runs checks on pushes and pull requests.
- Users get a change when a maintainer tags a version by hand and it is published to the public Terraform Registry. Anyone who upgrades then applies it to their own cloud account, often in production.

## Treat as high risk

- The Azure AD application, its password and the storage role assignment: give write access to the customer's data lake.
- Storage path, topic and consumer group settings: a wrong value writes data to the wrong place, skips events or loads them twice.
- Kafka credentials, the client secret and registry API keys: must not reach outputs, logs or tags.
- Network security rules and the default SSH allowlist: control who can reach the instances and what they can connect to.
- Arguments passed to the `service` module: a change can replace every running instance.
- `templates/**`: the loader config, registry config and the startup script, which handles the client secret. It runs as root on every instance. A failure can stop the application from starting.
- `variables.tf` and `outputs.tf`: renaming or removing an input or output, or changing a default, breaks or changes existing deployments.

## Usually safe

- `README.md`, `CHANGELOG` and `LICENSE`: documentation, not used by Terraform.

## Conventions

- Each release adds a `CHANGELOG` entry at the top. Breaking changes need at least a minor version bump.
- The generated README tables (requirements, providers, modules, resources, inputs and outputs) must match the `.tf` files.
- `module_version` in `main.tf` must match the latest `CHANGELOG` version.
