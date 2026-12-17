# Owning Email Alert API

The owning team for this repo is responsible for the following maintenance tasks:

- **Dependency Updates** (as required)
- **[Notify API key rotation][rotate-notify-keys]**. Notify's guidance is that keys
  should be rotated once every six months, when someone with access to a key leaves
  the team, or whenever you suspect a key has been compromised. You will need to
  rotate the keys for the following services:
  - [GOV.UK Email](https://www.notifications.service.gov.uk/services/539d63a1-701d-400d-ab11-f3ee2319d4d4)
  - [GOV.UK Email (Staging)](https://www.notifications.service.gov.uk/services/ecfc7e2f-5145-45a6-9413-5d9b6e813ea9)
  - [GOV.UK Email (integration)](https://www.notifications.service.gov.uk/services/b5213d78-8e54-4e76-8c0c-0adba7670579)
- **Email Alert API Microsoft Outlook shared mailboxes**: These can be accessed if you have Production Admin Access. We have the following accounts:
  - [Email Alert API Support](https://outlook.cloud.microsoft/mail/email-alert-api-support@dsit.gov.uk/)
  - [Email Alert API Alert Listener](https://outlook.cloud.microsoft/mail/email-alert-api-alert-listener@dsit.gov.uk/)

[rotate-notify-keys]: https://docs.publishing.service.gov.uk/manual/govuk-notify.html#rotating-api-keys
