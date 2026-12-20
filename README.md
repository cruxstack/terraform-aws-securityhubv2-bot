# terraform-aws-securityhubv2-bot

Terraform module to deploy the
[aws-securityhubv2-bot](https://github.com/cruxstack/aws-securityhubv2-bot), a
Lambda function that applies your rules to
[AWS Security Hub v2 findings](https://docs.aws.amazon.com/securityhub/latest/userguide/ocsf-findings.html)
and can post them to Slack.

## Features

- Suppress, resolve or archive findings automatically with your own rules
- Match findings by type, severity, product, resource, tag, account or region
- Works with GuardDuty, Inspector, Macie, Access Analyzer and Security Hub
- Optional Slack notifications with links to the finding in the console
- Console links can sign in through your IAM Identity Center access portal
- Keep rules in S3, next to rule files managed outside Terraform
- Pin any release of the bot, or build from its default branch

## Usage

```hcl
module "securityhub_bot" {
  source = "github.com/cruxstack/terraform-aws-securityhubv2-bot?ref=v1.x.x"

  name = "securityhub-bot"

  rules = [{
    name    = "suppress-low-severity-dev"
    enabled = true
    filters = {
      severity = ["Low"]
      accounts = ["123456789012"]
    }
    action = {
      status_id = 3
      comment   = "Auto-suppressed: low severity in dev"
    }
  }]
}
```

The machine running Terraform needs a BuildKit endpoint, which builds the bot
for the function's `lambda_config.architecture` (`x86_64` or `arm64`). The
[cruxstack/buildkit](https://registry.terraform.io/providers/cruxstack/buildkit/latest)
provider finds the one in Docker Desktop, OrbStack or Colima, or uses
`BUILDKIT_HOST`.

See [`examples/complete`](examples/complete) for Slack, S3 rules and a severity
filter.

## Inputs

This module also accepts the [`cloudposse/label/null`](https://registry.terraform.io/modules/cloudposse/label/null/latest) context inputs, such as `name`, `tags` and `context`.

| Name | Description | Type | Default | Required |
| --- | --- | --- | --- | --- |
| `rules` | List of automation rules for Security Hub findings. Each rule defines filters, actions, and notification settings. | `list(object)` | `[]` | no |
| `rules_s3_bucket` | S3 bucket configuration for storing automation rules. When enabled, set create=true to create a new bucket, or create=false to use the existing bucket in name. | `object` | `{}` | no |
| `slack_config` | Slack integration configuration for sending notifications. | `object` | `{}` | no |
| `aws_console_config` | AWS Console URL configuration for generating finding links. | `object` | `{}` | no |
| `eventbridge_rule_config` | Configuration for the EventBridge rule that triggers the Lambda function. | `object` | `{...}` | no |
| `bot_version` | Version of the SecurityHub bot to use. Use 'latest' for the main branch or a specific version tag like 'v0.1.0'. | `string` | `"latest"` | no |
| `lambda_config` | Configuration for the SecurityHub bot Lambda function. | `object` | `{}` | no |
| `lambda_log_retention_days` | Number of days to retain Lambda function logs in CloudWatch Logs. | `number` | `30` | no |
| `debug_enabled` | Enable debug logging in the Lambda function. | `bool` | `false` | no |

See the [registry](https://registry.terraform.io/modules/cruxstack/securityhubv2-bot/aws/latest?tab=inputs)
for every input.

## Outputs

| Name | Description |
| --- | --- |
| `cloudwatch_log_group_arn` | ARN of the CloudWatch Log Group for Lambda function logs |
| `cloudwatch_log_group_name` | Name of the CloudWatch Log Group for Lambda function logs |
| `eventbridge_rule_arn` | ARN of the EventBridge rule that triggers the Lambda function |
| `eventbridge_rule_name` | Name of the EventBridge rule that triggers the Lambda function |
| `lambda_function_arn` | ARN of the SecurityHub v2 bot Lambda function |
| `lambda_function_name` | Name of the SecurityHub v2 bot Lambda function |
| `lambda_function_qualified_arn` | Qualified ARN of the SecurityHub v2 bot Lambda function |
| `lambda_role_arn` | ARN of the IAM role used by the Lambda function |
| `lambda_role_name` | Name of the IAM role used by the Lambda function |
| `rules_s3_bucket_arn` | ARN of the S3 bucket for rules (if created) |
| `rules_s3_bucket_id` | ID of the S3 bucket for rules (if created) |

## Rules

An EventBridge rule sends each imported finding to the bot. The bot checks the
rules in order and applies the first one that matches: it sets the finding's
status and comment, then posts it to Slack unless `skip_notification` is
`true`. Findings that match no rule may still be posted to Slack. See the
[bot's documentation](https://github.com/cruxstack/aws-securityhubv2-bot) for
more on rules.

A rule matches when every filter it sets matches:

| Filter | Example |
| --- | --- |
| `finding_types` | `["Execution:Runtime/NewBinaryExecuted"]` |
| `severity` | `["Critical", "High", "Medium", "Low"]` |
| `product_name` | `["GuardDuty", "Inspector"]` |
| `resource_types` | `["AWS::EC2::Instance"]` |
| `resource_tags` | `[{ name = "Environment", value = "dev" }]` |
| `accounts` | `["123456789012"]` |
| `regions` | `["us-east-1"]` |

`action.status_id` is an
[OCSF 1.6.0](https://schema.ocsf.io/1.6.0/classes/detection_finding) status:

| ID | Status | Use for |
| --- | --- | --- |
| 0 | Unknown | |
| 1 | New | |
| 2 | In Progress | |
| 3 | Suppressed | Benign findings and false positives |
| 4 | Resolved | Remediated issues |
| 5 | Archived | Accepted behavior |
| 6 | Deleted | Findings created in error |
| 99 | Other | |

### S3 rule storage

Rules in `rules` reach the Lambda function as an environment variable, which
caps their JSON at 3,276 bytes. To lift the cap, turn S3 storage on:

```hcl
rules_s3_bucket = {
  enabled = true
  create  = true # false to use the existing bucket in name
  name    = "securityhub-rules"
  prefix  = "rules/"
}
```

The module then writes each rule in `rules` to the bucket instead, as
`<prefix><position>-<rule name>.json` (for example `rules/0000-dev.json`). The
bot reads every `.json` file under the prefix in key order, each holding one
rule or a list of rules. Files you add yourself sort after the module's when
their names start with a letter. A created bucket is versioned, encrypted and
private.

## Slack

Create a Slack app with the `chat:write` scope, install it, invite it to the
channel, and pass its bot token and the channel ID:

```hcl
slack_config = {
  enabled = true
  token   = var.slack_bot_token
  channel = "C0123456789"
}
```

The module stores the token in an SSM `SecureString` parameter and passes the
function its ARN, which needs bot v0.1.9 or later if you pin `bot_version`. The
token is still kept in Terraform state, and a running function picks up a new
token on its next cold start.

Each message links to the finding in the Security Hub console. Set
`aws_console_config` to change the links:

- `base_url`: console URL; defaults to `https://console.aws.amazon.com`.
- `access_portal_url` and `access_role_name`: an IAM Identity Center access
  portal and role. With both set, links sign in to the finding's account
  through the portal.
- `securityhub_region`: region of the Security Hub console to open; defaults
  to the module's region.

## Filtering events

By default the bot receives every `Findings Imported V2` event from
`aws.securityhub`. To cut volume, pass your own pattern, for example only
critical and high findings:

```hcl
eventbridge_rule_config = {
  event_pattern = {
    source      = ["aws.securityhub"]
    detail-type = ["Findings Imported V2"]
    detail = {
      findings = {
        severity = ["Critical", "High"]
      }
    }
  }
}
```

## License

Apache-2.0. See [LICENSE](LICENSE).
