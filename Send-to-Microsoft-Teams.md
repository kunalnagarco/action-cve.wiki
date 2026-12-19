Microsoft retired Office 365 connectors, including the old channel incoming webhooks, in [May 2026](https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook). If you used one, create a replacement with the Workflows app:

1. In Teams, open the menu next to the channel and choose **Workflows**.
2. Pick the **Send webhook alerts to a channel** template and follow the steps.
3. Copy the webhook URL into a repository secret.

Microsoft's [guide to webhooks with Workflows](https://support.microsoft.com/en-us/office/send-messages-in-teams-using-incoming-webhooks-323660ec-12ca-40b1-a1d3-a3df47e808c4) has more detail.

## Usage

```yaml
- uses: kunalnagarco/action-cve@vX.X.X
  with:
    token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
    microsoft_teams_webhook: ${{ secrets.MICROSOFT_TEAMS_WEBHOOK }}
```

Teams limits a message to 28 KB, which is roughly 10 to 15 alerts. Longer lists arrive as several messages, headed "part 1 of 3" and so on. This needs v2.0.1 or later; earlier versions send one message, which Teams can reject.

## Screenshot

![microsoft-teams](https://user-images.githubusercontent.com/2741371/149636328-09cbfcab-cbe2-4a72-a52c-bf3394c51fa1.png)