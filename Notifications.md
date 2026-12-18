# Notifications

UsagePossible sends alerts, reports and provider health changes on **channels**. An admin sets them
up under **Admin › Channels**; viewers do not see the page.

## Adding a channel

Select a type, give the channel a name and fill in what the type needs:

| Type | Setting | Secret |
| --- | --- | --- |
| ntfy | Topic URL, such as `https://ntfy.sh/my-usage` | Access token (optional) |
| Email (SMTP) | Recipient, SMTP host (`host:port`, port 587 if left out), sender and SMTP user | SMTP password (optional) |
| Webhook | URL; the body is JSON with `subject`, `body` and `sentAt` | Bearer token (optional) |
| Gotify | Server URL | App token |
| Pushover | User key | App token |
| Pushbullet | | Access token |
| Discord | | Webhook URL |
| Slack | | Webhook URL |
| Telegram | Chat id | Bot token |

A URL may point at a server on your own network. The secret is encrypted when it is saved and never
shown again: the page shows only its last four characters. To change it, edit the channel and type a
new one; leave it blank to keep it.

Select **Test** to send a test message. A test that fails keeps its error on the page until you
dismiss it, with a button to copy it.

### Email and encryption

Port 465 uses TLS from the start; any other port uses STARTTLS. If the server offers no TLS,
UsagePossible does not send the SMTP password, and the channel's messages fail with a message that
says so. Turn on **Allow unencrypted SMTP** on the channel only for a server you trust on a network
you trust.

## What goes where

Each channel takes the alerts whose severity is in its range: **Alerts from** a severity (the form
proposes Warning) and, if you want, **up to** a severity. For example, send Critical alerts to your
phone with ntfy, and Info to Warning alerts to email. A channel set to **No alerts** gets none.

**Provider health changes** go only to the channels with that switch on, whatever their severity
range. Reports go to the channels the report names.

A channel that is switched off gets nothing until it is switched on.

## When a message cannot be sent

Messages wait in an outbox, which is sent every 20 seconds, 50 messages at a time. A channel that
does not answer within 30 seconds counts as a failure and does not hold up the others. A failed
message is tried again after 1, 2, 4, 8 minutes and so on, never more than 6 hours apart; after 20
attempts it is given up.

The Channels page shows how many messages wait on each channel and the last error, and lists every
message not delivered yet. **Retry now** sends a message again at once, also one that was given up.
An alert whose message is not delivered is marked as undelivered.

Removing a channel removes its waiting messages and its secret.

## Reports as a link

On a server, a report sent by email can carry a link to the report instead of the file. Set
`USAGEP_PUBLIC_URL` to the address people open the server at, such as
`https://usage.example.com`, and choose to send the report as a link. Without that address, and
always on the desktop, the report is attached to the email.
