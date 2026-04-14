![marketing](https://user-images.githubusercontent.com/2741371/146811728-d2d9302b-f7f9-4296-82e3-e9812e562af9.png)

## @kunalnagarco/action-cve

A [GitHub action](https://github.com/features/actions) that sends Dependabot Vulnerability Alerts to multiple sources:

- Slack
- Microsoft Teams
- PagerDuty
- Zenduty
- Email

## Usage

```yaml
name: 'Check for Vulnerabilities'

on:
  schedule:
    - cron: '0 */6 * * *' # every 6 hours

jobs:
  main:
    runs-on: ubuntu-latest
    steps:
      # X.X.X - Latest version available at: https://github.com/kunalnagarco/action-cve/releases
      - uses: kunalnagarco/action-cve@vX.X.X
        with:
          token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
          org: ${{ secrets.ORG_NAME }}
          enterprise: ${{ secrets.ENTERPRISE_NAME }}
          slack_webhook: ${{ secrets.SLACK_WEBHOOK }}
          pager_duty_integration_key: ${{ secrets.PAGER_DUTY_INTEGRATION_KEY }}
          zenduty_integration_key: ${{ secrets.ZENDUTY_INTEGRATION_KEY }}
          # zenduty_api_key: ${{ secrets.ZENDUTY_API_KEY }}         # deprecated
          # zenduty_service_id: ${{ secrets.ZENDUTY_SERVICE_ID }}   # deprecated
          # zenduty_escalation_policy_id: ${{ secrets.ZENDUTY_ESCALATION_POLICY_ID }} # deprecated
          microsoft_teams_webhook: ${{ secrets.MICROSOFT_TEAMS_WEBHOOK }}
          email_from: from@email.com
          email_list: channelOne@email.com,channelTwo@email.com
          email_subject: My Custom Email Subject
          email_transport_ses_region: ${{ secrets.AWS_SES_REGION }}
          email_transport_ses_access_key_id: ${{ secrets.AWS_SES_ACCESS_KEY_ID }}
          email_transport_ses_secret_access_key: ${{ secrets.AWS_SES_SECRET_ACCESS_KEY }}
          email_transport_smtp_host: smtp.gmail.com
          email_transport_smtp_port: 587
          email_transport_smtp_user: smtpUser@email.com
          email_transport_smtp_password: smtpPassword
          count: 10
          severity: low,medium
          ecosystem: npm,pip
          ignore: lodash,axios
```

## Action Inputs

| Input                        | Description                                                                                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `token`                      | [Required] GitHub Personal Access Token. Create one [here](https://github.com/settings/tokens)                                                                                 |
| `org`                      | Org name to support Org level alerts. More info [here](https://docs.github.com/en/rest/dependabot/alerts?apiVersion=2022-11-28#list-dependabot-alerts-for-an-organization) |
| `enterprise`                      | Enterprise name to support Enterprise level alerts. More info [here](https://docs.github.com/en/rest/dependabot/alerts?apiVersion=2022-11-28#list-dependabot-alerts-for-an-enterprise) |
| `slack_webhook`              | Slack Incoming Webhook URL. More info [here](https://slack.com/apps/A0F7XDUAZ-incoming-webhooks)                                                                    |
| `pager_duty_integration_key` | Pager Duty Service Integration Key. Also known as Routing key. More info [here](https://support.pagerduty.com/docs/services-and-integrations#section-events-api-v2) |
| `zenduty_integration_key`                      | Zenduty Integration Key (preferred). Create a Generic Integration in your Zenduty service. More info on the [Send alerts to Zenduty](https://github.com/kunalnagarco/action-cve/wiki/Send-alerts-to-Zenduty) page |
| `zenduty_api_key`                      | *(Deprecated)* Zenduty API Key. Use `zenduty_integration_key` instead                                                                                 |
| `zenduty_service_id`                      | *(Deprecated)* Zenduty Service ID, required with `zenduty_api_key`. More info [here](https://docs.zenduty.com/docs/services)                                                                                 |
| `zenduty_escalation_policy_id`                      | *(Deprecated)* Zenduty Escalation Policy ID, required with `zenduty_api_key`. More info [here](https://docs.zenduty.com/docs/escalationpolicies)                                                                                 |
| `count`                      | Number of alerts to send. Defaults to `20`                                                                                                                          
| `severity`                      | Comma separated list of severities. E.g. low,medium,high,critical (NO SPACES BETWEEN COMMA AND SEVERITY)                                                                                                                          
| `email_from`                      | Email from address                                                                                                                          
| `email_list`                      | Comma-separated list of emails to send the notification to as bcc
| `email_subject`                      | Custom email subject (not required, default is provided)
| `email_transport_ses_region`                      | AWS SES region e.g. `us-east-1`. More info on the [Send alerts to email](https://github.com/kunalnagarco/action-cve/wiki/Send-alerts-to-email) page
| `email_transport_ses_access_key_id`                      | AWS SES Access Key ID
| `email_transport_ses_secret_access_key`                      | AWS SES Secret Access Key
| `email_transport_smtp_host`                      | SMTP host (default: `smtp.gmail.com`)
| `email_transport_smtp_port`                      | SMTP port (default: `587` for TLS, use `465` for STARTTLS)
| `email_transport_smtp_user`                      | SMTP Username
| `email_transport_smtp_password`                      | SMTP Password
| `ecosystem`                      | Comma-separated list of ecosystems to filter alerts by. E.g. `npm,pip` (NO SPACES BETWEEN COMMA AND ECOSYSTEM)
| `ignore`                      | Comma-separated list of package names to suppress alerts for. E.g. `lodash,axios` (NO SPACES BETWEEN COMMA AND PACKAGE NAME)
| `microsoft_teams_webhook`                      | Create an [incoming webhook here](https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook?tabs=dotnet)

### Generating a GitHub Personal Access Token in an org

If you're using this action in an org where people are always joining/leaving, you can use a GitHub action to generate the token that requires you to set up a GitHub application. Here's one way to set this up:

```
- name: Get Token
  id: get_workflow_token
  uses: peter-murray/workflow-application-token-action@v1
  with:
    application_id: ${{ secrets.YOUR_APP_ID }}
    application_private_key: ${{ secrets.YOUR_APP_PRIVATE_KEY }}

- uses: kunalnagarco/action-cve@v1.7.13
  with:
    token: ${{ steps.get_workflow_token.outputs.token }}
```


## Attributions

- Bug icon: Made by Freepik from [https://www.flaticon.com/](https://www.flaticon.com/)
