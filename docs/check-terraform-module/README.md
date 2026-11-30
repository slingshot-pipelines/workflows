# check-terraform-module

Workflow definition: [check-terraform-module.yml](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-terraform-module.yml)

Lints a single Terraform module for a component using the specified Terraform and
Terragrunt versions.
It resolves the module directory from component metadata and formats the module,
regenerates its docs, and commits any changes.
Use this workflow to catch module-level issues before the module is tagged and released.

## Inputs

<!-- AUTO-DOC-INPUT:START - Do not remove or modify this section -->

|       INPUT        |  TYPE  | REQUIRED |  DEFAULT   | DESCRIPTION |
|--------------------|--------|----------|------------|-------------|
|     COMPONENT      | string |   true   |            |             |
| TERRAFORM_VERSION  | string |  false   | `"latest"` |             |
| TERRAGRUNT_VERSION | string |  false   | `"latest"` |             |

<!-- AUTO-DOC-INPUT:END -->


## Secrets

<!-- AUTO-DOC-SECRETS:START - Do not remove or modify this section -->

|         SECRET         | REQUIRED | DESCRIPTION |
|------------------------|----------|-------------|
|  WRITER_APP_CLIENT_ID  |  false   |             |
| WRITER_APP_PRIVATE_KEY |  false   |             |

<!-- AUTO-DOC-SECRETS:END -->


## Outputs

<!-- AUTO-DOC-OUTPUT:START - Do not remove or modify this section -->
No outputs.
<!-- AUTO-DOC-OUTPUT:END -->
