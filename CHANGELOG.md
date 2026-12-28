# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- The `aws-ses` guide named the wrong IAM action. The provider needs `ses:SendRawEmail`: with `ses:SendEmail` alone,
  Amazon SES refuses every email with HTTP 403.

## [1.1.1] - 2026-12-28

### Fixed

- Every service: a caller can now tell a temporary failure from a refusal. The `EmailException` for a throttled request
  or a server error has an `IOException` in its causes, as the one for a network error already did. That includes busy
  token and credential endpoints, and a send that timed out waiting for another send's access token. Refusals have none,
  and neither do the used up quotas that Resend and Google report with an error of their own. Each provider still makes
  one attempt.
- Local errors that trying again does not cure no longer carry an `IOException`: an email that cannot be composed or
  serialised, claims that cannot be signed, a Google key file or an AWS profile file that cannot be read. The message
  names the reason or the class of the error.
- `aws-ses`: `LimitExceededException`, a limit on the number of resources, is no longer reported as a used up sending
  rate or quota.
- `microsoft-365`: HTTP 507, a mailbox out of storage, is a refusal with advice of its own.
- `aws-ses`: an email that SES accepted with a response that cannot be read is no longer reported with an `IOException`
  cause, which told a caller that retries to send it again.

## [1.1.0] - 2026-12-23

### Security

- Email addresses with a quoted local part, such as `"a,b"@example.com`, are refused. The quotes can hide a second
  address, and software that ignores them could send a password reset there. This applies to recipients and to the
  realm's From, Reply-To and envelope-from addresses.
- `aws-ses`: exceptions no longer carry credentials or configured URLs into the server log. An invalid
  `AWS_CONTAINER_AUTHORIZATION_TOKEN` was logged in full, and so were malformed container and EC2 metadata endpoint URLs.
  Those URLs are now also refused when they contain a user name or a password.
- Error text from a service no longer keeps part of an address with an apostrophe or another unusual character, such as
  the `o'` of `o'brien@example.com`.

### Added

- `resend` ([Resend](docs/providers/resend.md)): sends through the Resend send email API, with an API key.
- `sendgrid` ([SendGrid](docs/providers/sendgrid.md)): sends through the v3 Mail Send API, global or EU, with an API key.
- `mailgun` ([Mailgun](docs/providers/mailgun.md)): sends the raw message through the `messages.mime` API, US, EU or AU,
  with an API key.
- `postmark` ([Postmark](docs/providers/postmark.md)): sends through the Email API, with a server token.
- `google-workspace` ([Google Workspace](docs/providers/google-workspace.md)): sends through the Gmail API with
  domain-wide delegation, using the platform's identity or a service account key file.
- `microsoft-365` ([Microsoft 365](docs/providers/microsoft-365.md)): sends through Microsoft Graph `sendMail`, with
  workload identity federation or a client secret.

### Changed

- The project is now `keycloak-email-senders`, and the jar is `keycloak-email-sender-aws-ses-<version>.jar`. **When you
  upgrade, delete the old `keycloak-aws-ses-email-sender-<version>.jar` from `providers/`**: both jars register the
  `aws-ses` provider. The provider id and its options are unchanged.
- Built and tested against Keycloak 26.8.4.
- An `endpoint` that contains a user name or a password is refused at startup, because the startup log prints it.
- Error text from Amazon SES is shown on one line and cut at 500 characters.
- Control characters in the From and Reply-To display names are replaced with a space.
- Error messages and warnings name the options in Keycloak's current form, such as
  `--spi-email-sender--aws-ses--region`.

## [1.0.1] - 2026-12-21

### Security

- Internationalised email domains are refused instead of being converted to punycode. Java's conversion
  (IDNA2003) maps some domains onto different ones (`straße.de` becomes `strasse.de`), so a password reset could
  reach a different domain. This is the same flaw as Keycloak's CVE-2026-133227. Configure such addresses with
  their ASCII-compatible form (`xn--…`).

### Changed

- Built and tested against Keycloak 26.8.3.

## [1.0.0] - 2026-12-04

### Added

- First release: an `aws-ses` email sender for Keycloak 26.8.2 that sends realm email through the Amazon SES v2
  API, signed with SigV4, using the standard AWS credential chain (environment, system properties, profile, web
  identity, ECS and EKS Pod Identity container credentials, EC2 IMDSv2).

[Unreleased]: https://github.com/lorexoff/keycloak-email-senders/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/lorexoff/keycloak-email-senders/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/lorexoff/keycloak-email-senders/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/lorexoff/keycloak-email-senders/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/lorexoff/keycloak-email-senders/releases/tag/v1.0.0
