1. [Enable Dependabot alerts](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/configuring-dependabot-alerts) for the repository.

2. Create a [personal access token](https://github.com/settings/tokens) that can read them and add it to the [repository's secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions):
   - fine-grained token: **Dependabot alerts: read**
   - classic token: the `security_events` scope

   You can also use a GitHub App or the built-in `GITHUB_TOKEN`. See [Authentication](https://github.com/kunalnagarco/action-cve#authentication).

3. Set up a destination: [Slack](Send-alerts-to-Slack), [Microsoft Teams](Send-to-Microsoft-Teams), [PagerDuty](Send-alerts-to-PagerDuty), [Zenduty](Send-alerts-to-Zenduty) or [email](Send-alerts-to-email).

4. Add the workflow from the [quick start](https://github.com/kunalnagarco/action-cve#quick-start) and run it once by hand from the Actions tab to check that a message arrives.
