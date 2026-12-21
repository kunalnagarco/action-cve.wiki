Create a [Service Integration](https://support.pagerduty.com/docs/services-and-integrations#section-events-api-v2) in PagerDuty that uses Events API v2. This will give you an Integration key that can be used in the action.

## Usage

```yaml
- uses: kunalnagarco/action-cve@vX.X.X
  with:
    token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
    pager_duty_integration_key: ${{ secrets.PAGER_DUTY_INTEGRATION_KEY }}
```

All alerts from a run are sent as one event with severity `info`. Each run triggers a new event, so a frequent schedule can open many incidents.

If PagerDuty rejects the event, the workflow fails with the reason. Before v2.0.1, some rejections were not reported.

The event lists each alert's package, repository, severity, versions, summary and advisory link. From v2.0.3 it leaves out the full advisory text, so that it stays under PagerDuty's 512 KB limit up to roughly 900 alerts. Before v2.0.3, the limit was reached at about 85 alerts.

## Screenshot

(Right click and open image in a new tab)

![alert-pager-duty](https://user-images.githubusercontent.com/2741371/129468542-33ecda7a-7696-40c8-99e4-76d327fca959.png)