# terragrunt-apply

Workflow definition: [terragrunt-apply.yml](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/terragrunt-apply.yml)

Applies Terragrunt infrastructure changes for a set of stacks in parallel.
For each stack it assumes the AWS role defined in `stack.yml`, optionally restores a
build cache, and runs `terragrunt stack run apply`.
This is a low-level building block typically called by `deploy-terragrunt-infra` rather
than invoked directly.

The apply job sets its GitHub [`environment`](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment) to the `STACK` input, so
protection rules and environment secrets apply, and the AWS OIDC `sub` claim becomes
`repo:<owner>/<repo>:environment:<STACK>`.

## Inputs

<!-- AUTO-DOC-INPUT:START - Do not remove or modify this section -->

|       INPUT        |  TYPE  | REQUIRED |  DEFAULT   |                                                              DESCRIPTION                                                               |
|--------------------|--------|----------|------------|----------------------------------------------------------------------------------------------------------------------------------------|
|  BUILD_CACHE_KEY   | string |  false   |            |                         If set, the action will try <br>to restore a build cache using <br>the specified key                           |
|  BUILD_CACHE_PATH  | string |  false   |            |                          If set, the action will try <br>to restore a build cache for <br>the specified path                           |
|     COMPONENT      | string |   true   |            |                                                                                                                                        |
|   SLACK_CHANNEL    | string |  false   |            | If set (along with the SLACK_BOT_TOKEN secret), a Slack message <br>announcing the deployment result will be <br>sent to this channel  |
|       STACK        | string |   true   |            |                                                          The stack to deploy                                                           |
|     STACKS_DIR     | string |   true   |            |                                                                                                                                        |
|        TAG         | string |   true   |            |                                                                                                                                        |
| TERRAFORM_VERSION  | string |  false   | `"latest"` |                                                                                                                                        |
| TERRAGRUNT_VERSION | string |  false   | `"latest"` |                                                                                                                                        |

<!-- AUTO-DOC-INPUT:END -->


## Secrets

<!-- AUTO-DOC-SECRETS:START - Do not remove or modify this section -->

|                SECRET                | REQUIRED |                                                     DESCRIPTION                                                     |
|--------------------------------------|----------|---------------------------------------------------------------------------------------------------------------------|
|         READER_APP_CLIENT_ID         |  false   |                   The client ID of the GitHub <br>App used to read from private <br>repositories                    |
|        READER_APP_PRIVATE_KEY        |  false   |                  The private key of the GitHub <br>App used to read from private <br>repositories                   |
|           SLACK_BOT_TOKEN            |  false   | If set (along with the SLACK_CHANNEL input), a Slack message <br>announcing the deployment result will be <br>sent  |
|       TERRAFORM_GITHUB_APP_ID        |  false   |                   The ID of the GitHub App <br>used to authenticate Terraform's GitHub provider                     |
| TERRAFORM_GITHUB_APP_INSTALLATION_ID |  false   |           The installation ID of the GitHub <br>App used to authenticate Terraform's GitHub <br>provider            |
|   TERRAFORM_GITHUB_APP_PRIVATE_KEY   |  false   |     The private key (PEM contents) of the <br>GitHub App used to authenticate Terraform's <br>GitHub provider       |

<!-- AUTO-DOC-SECRETS:END -->


## Outputs

<!-- AUTO-DOC-OUTPUT:START - Do not remove or modify this section -->
No outputs.
<!-- AUTO-DOC-OUTPUT:END -->
