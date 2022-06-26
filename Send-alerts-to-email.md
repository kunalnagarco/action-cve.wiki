## Intro

This action uses the [Nodemailer](https://nodemailer.com/about/) package to send emails. For now, only the [SMTP transport](https://nodemailer.com/smtp/) is supported. 

There are plans to support multiple transports in the future like [AWS SES](https://aws.amazon.com/ses/).

## Usage

For enabling email notifications, please send the email specific action variables found [here](https://github.com/kunalnagarco/action-cve/wiki#usage).

**Note:** Please make sure to add these variables as [Repository Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository) so as to not leak sensitive information in action logs.

## Email previews

Here are a few screenshots of the email in different clients.

### Gmail

![image](https://user-images.githubusercontent.com/2741371/175795999-96372f89-4d2f-4868-828d-e8ffa19a681d.png)

### Outlook

![image](https://user-images.githubusercontent.com/2741371/175795948-b54dc6a2-52c4-4a44-a62a-db732c46f965.png)

### Apple Mail

![image](https://user-images.githubusercontent.com/2741371/175796040-c2480f61-0734-4c80-ac36-d59d7d4acb3b.png)

