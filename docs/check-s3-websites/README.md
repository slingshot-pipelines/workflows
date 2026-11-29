# {WORKFLOW_TITLE}

Workflow definition: [check-s3-websites.yml](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/check-s3-websites.yml)

## Inputs

<!-- AUTO-DOC-INPUT:START - Do not remove or modify this section -->

|       INPUT        |  TYPE  | REQUIRED |  DEFAULT   | DESCRIPTION |
|--------------------|--------|----------|------------|-------------|
|     COMPONENTS     | string |   true   |            |             |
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
