# deploy-s3-website

Workflow definition: [deploy-s3-website.yml](https://github.com/slingshot-pipelines/workflows/blob/main/.github/workflows/deploy-s3-website.yml)

Builds and deploys a static website component to S3 and CloudFront, entirely
through its infrastructure.
It builds the site (`make build`) with the environment-specific variables from
`deployments/<environment>/deployment.yml`, caches the build output, then applies the
Terragrunt stacks in `subpaths.infra` for the environment with the build output
available to them. The infrastructure uploads the files to the S3 bucket and invalidates
the CloudFront cache when they change (see the
[terraform-s3-website](https://github.com/slingshot-pipelines/terraform-s3-website)
module), so the site can never be deployed before its infrastructure exists.

The component must declare `subpaths`: the site is built in `subpaths.src`, the output
of `subpaths.build` is made available to Terraform, and `subpaths.infra` holds the
Terragrunt `units` and `stacks`.

## Inputs

<!-- AUTO-DOC-INPUT:START - Do not remove or modify this section -->

|       INPUT        |  TYPE  | REQUIRED | DEFAULT |                                                                                                 DESCRIPTION                                                                                                 |
|--------------------|--------|----------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     COMPONENT      | string |   true   |         |                                                                                                                                                                                                             |
|    ENVIRONMENT     | string |   true   |         |                                                                                                                                                                                                             |
|   SLACK_CHANNEL    | string |  false   |         | If set (along with the SLACK_BOT_TOKEN secret), a Slack message <br>announcing the deployment result will be sent <br>to this channel |
|        TAG         | string |   true   |         |                                                                                                                                                                                                             |
| TERRAFORM_VERSION  | string |   true   |         |                                                                                                                                                                                                      |
| TERRAGRUNT_VERSION | string |   true   |         |                                                                                                                                                                                                      |

<!-- AUTO-DOC-INPUT:END -->


## Secrets

<!-- AUTO-DOC-SECRETS:START - Do not remove or modify this section -->

|     SECRET      | REQUIRED |                                                            DESCRIPTION                                                             |
|-----------------|----------|------------------------------------------------------------------------------------------------------------------------------------|
| SLACK_BOT_TOKEN |  false   | If set (along with the SLACK_CHANNEL input), a Slack message <br>announcing the deployment result will be sent  |

<!-- AUTO-DOC-SECRETS:END -->


## Outputs

<!-- AUTO-DOC-OUTPUT:START - Do not remove or modify this section -->
No outputs.
<!-- AUTO-DOC-OUTPUT:END -->
