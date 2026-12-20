Ideally, you'd want to send these alerts to a dedicated Slack channel. Create a [Webhook URL](https://api.slack.com/messaging/webhooks) for the channel and add it to the repository's secrets. You may also use the [Incoming Webhooks Slack app](https://slack.com/apps/A0F7XDUAZ-incoming-webhooks?tab=more_info) that makes it a lot easier.

## Usage

```yaml
- uses: kunalnagarco/action-cve@vX.X.X
  with:
    token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
    slack_webhook: ${{ secrets.SLACK_WEBHOOK }}
```

Slack limits the size of a message, so longer lists arrive as several messages, headed "part 1 of 3" and so on. This needs v2.0.2 or later; earlier versions send one message, which Slack can reject.

## Screenshot

![alert-slack](https://user-images.githubusercontent.com/2741371/129468522-c5876071-3d86-4ff1-b6ae-deb42785f714.png)