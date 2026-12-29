# Send Keycloak email without SMTP

![Keycloak connected to seven email services](assets/banner.svg)

**Keycloak email senders** are open source Keycloak extensions that send password reset, verification and every other
realm email through the HTTP API of your email service instead of SMTP. There is one jar for each service: install only
the one you use.

| Service | How it authenticates | Tried with a real account | Guide |
|---|---|---|---|
| Amazon SES | IAM role or access keys | ✅ | [Keycloak with Amazon SES](providers/aws-ses.md) |
| Microsoft 365 | Workload identity federation or client secret | Not yet | [Keycloak with Microsoft Graph](providers/microsoft-365.md) |
| Google Workspace | Platform identity or key file, with domain-wide delegation | Not yet | [Keycloak with the Gmail API](providers/google-workspace.md) |
| SendGrid | API key | Not yet | [Keycloak with SendGrid](providers/sendgrid.md) |
| Mailgun | API key | Not yet | [Keycloak with Mailgun](providers/mailgun.md) |
| Postmark | Server token | Not yet | [Keycloak with Postmark](providers/postmark.md) |
| Resend | API key | ✅ | [Keycloak with Resend](providers/resend.md) |

All of them are tested on a real Keycloak against a stub of the service's API.
[Source code](https://github.com/lorexoff/keycloak-email-senders) ·
[Download](https://github.com/lorexoff/keycloak-email-senders/releases/latest) ·
[Compatible Keycloak versions](https://github.com/lorexoff/keycloak-email-senders/blob/main/README.md#compatibility) · Apache License 2.0

## Questions

### Can Keycloak send email without SMTP?

Not by itself: Keycloak's built-in email sender uses SMTP. An extension can replace it. With one of these providers,
Keycloak needs only outbound HTTPS, so it also works where the SMTP ports are blocked.

### Can Keycloak send email with Amazon SES and an IAM role?

Yes, with the [`aws-ses` provider](providers/aws-ses.md). The SMTP interface of SES
[does not accept temporary credentials](https://docs.aws.amazon.com/ses/latest/dg/smtp-credentials.html), so it cannot
use a role. The SES API can.

### Can Keycloak send email from Microsoft 365 without SMTP AUTH?

Yes, with the [`microsoft-365` provider](providers/microsoft-365.md), which calls Microsoft Graph. Keycloak can also use
[SMTP with OAuth](https://www.keycloak.org/2025/05/send-mails-xoauth-26-2) without an extension; that still needs SMTP
AUTH on the mailbox and a client secret in the realm.

### Where is the API key stored?

In a server option or an environment variable, never in the realm's email settings. An administrator of a realm cannot
read it. Amazon SES, Microsoft 365 and Google Workspace can work without any stored secret.

### Do the email templates change?

No. Themes, templates, subjects and the realm's *From* and *Reply to* settings work as before.
