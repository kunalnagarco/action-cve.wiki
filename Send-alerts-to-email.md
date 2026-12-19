## Intro

This action uses the [Nodemailer](https://nodemailer.com/about/) package to send emails. Two transports are supported:

- **AWS SES** — recommended for production use
- **SMTP** — for any SMTP-compatible mail server

SES is used when `email_transport_ses_region`, `email_transport_ses_access_key_id`, and `email_transport_ses_secret_access_key` are all provided. If only SMTP credentials are provided, SMTP is used instead.

## Usage

**Note:** Please make sure to add these variables as [Repository Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository) so as to not leak sensitive information in action logs.

### AWS SES Transport

```yaml
- uses: kunalnagarco/action-cve@vX.X.X
  with:
    token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
    email_from: from@email.com
    email_list: channelOne@email.com,channelTwo@email.com
    email_transport_ses_region: ${{ secrets.AWS_SES_REGION }}
    email_transport_ses_access_key_id: ${{ secrets.AWS_SES_ACCESS_KEY_ID }}
    email_transport_ses_secret_access_key: ${{ secrets.AWS_SES_SECRET_ACCESS_KEY }}
```

| Input | Description |
|---|---|
| `email_transport_ses_region` | AWS SES region e.g. `us-east-1` |
| `email_transport_ses_access_key_id` | AWS SES Access Key ID |
| `email_transport_ses_secret_access_key` | AWS SES Secret Access Key |

### SMTP Transport

```yaml
- uses: kunalnagarco/action-cve@vX.X.X
  with:
    token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
    email_from: from@email.com
    email_list: channelOne@email.com,channelTwo@email.com
    email_transport_smtp_host: smtp.gmail.com
    email_transport_smtp_port: 587
    email_transport_smtp_user: ${{ secrets.SMTP_USER }}
    email_transport_smtp_password: ${{ secrets.SMTP_PASSWORD }}
```

| Input | Description | Default |
|---|---|---|
| `email_transport_smtp_host` | SMTP host | `smtp.gmail.com` |
| `email_transport_smtp_port` | SMTP port (`587` for STARTTLS, `465` for TLS from the start) | `587` |
| `email_transport_smtp_user` | SMTP Username | — |
| `email_transport_smtp_password` | SMTP Password | — |

## Email previews

Here are a few screenshots of the email in different clients.

### Gmail

![image](https://user-images.githubusercontent.com/2741371/175795999-96372f89-4d2f-4868-828d-e8ffa19a681d.png)

### Outlook

![image](https://user-images.githubusercontent.com/2741371/175795948-b54dc6a2-52c4-4a44-a62a-db732c46f965.png)

### Apple Mail

![image](https://user-images.githubusercontent.com/2741371/175796040-c2480f61-0734-4c80-ac36-d59d7d4acb3b.png)
