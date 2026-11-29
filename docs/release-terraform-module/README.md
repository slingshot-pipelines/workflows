# release-terraform-module

Workflow definition: [release-terraform-module.yml](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/release-terraform-module.yml)

Tags and releases a single Terraform module component.
When files under the component's `path` (default: the repository root) changed, it tags the module with a semver patch
release and floating major/minor tags via `tag-and-release`.
The tag prefix comes from the component's optional `tag-prefix` field, which defaults to `v`.
Use this workflow to publish new module versions that consumers can pin in their
Terraform or Terragrunt configurations.

## Inputs

<!-- AUTO-DOC-INPUT:START - Do not remove or modify this section -->

|   INPUT   |  TYPE  | REQUIRED | DEFAULT | DESCRIPTION |
|-----------|--------|----------|---------|-------------|
| COMPONENT | string |   true   |         |             |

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
