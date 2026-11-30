# deploy-terragrunt-infra

Workflow definition: [deploy-terragrunt-infra.yml](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/deploy-terragrunt-infra.yml)

Applies Terragrunt infrastructure changes for a component.
It detects which stacks have changed (or applies all stacks when `ALL` is set), then
runs `terragrunt-apply` on each affected stack in parallel.
Optionally restores a build cache so pre-built artifacts (such as Lambda binaries) are
available during apply.

## Inputs

<!-- AUTO-DOC-INPUT:START - Do not remove or modify this section -->

|       INPUT        |  TYPE  | REQUIRED |  DEFAULT   |                                                              DESCRIPTION                                                               |
|--------------------|--------|----------|------------|----------------------------------------------------------------------------------------------------------------------------------------|
|     COMPONENT      | string |   true   |            |                                                                                                                                        |
|    ENVIRONMENT     | string |   true   |            |                                                                                                                                        |
|   SLACK_CHANNEL    | string |  false   |            | If set (along with the SLACK_BOT_TOKEN secret), a Slack message <br>announcing the deployment result will be <br>sent to this channel  |
|        TAG         | string |   true   |            |                                                                                                                                        |
| TERRAFORM_VERSION  | string |  false   | `"latest"` |                                                                                                                                        |
| TERRAGRUNT_VERSION | string |  false   | `"latest"` |                                                                                                                                        |

<!-- AUTO-DOC-INPUT:END -->


## Secrets

<!-- AUTO-DOC-SECRETS:START - Do not remove or modify this section -->

|                SECRET                | REQUIRED |                                                     DESCRIPTION                                                     |
|--------------------------------------|----------|---------------------------------------------------------------------------------------------------------------------|
|         READER_APP_CLIENT_ID         |  false   |                                                                                                                     |
|        READER_APP_PRIVATE_KEY        |  false   |                                                                                                                     |
|           SLACK_BOT_TOKEN            |  false   | If set (along with the SLACK_CHANNEL input), a Slack message <br>announcing the deployment result will be <br>sent  |
|       TERRAFORM_GITHUB_APP_ID        |  false   |                                                                                                                     |
| TERRAFORM_GITHUB_APP_INSTALLATION_ID |  false   |                                                                                                                     |
|   TERRAFORM_GITHUB_APP_PRIVATE_KEY   |  false   |                                                                                                                     |

<!-- AUTO-DOC-SECRETS:END -->


## Outputs

<!-- AUTO-DOC-OUTPUT:START - Do not remove or modify this section -->
No outputs.
<!-- AUTO-DOC-OUTPUT:END -->
