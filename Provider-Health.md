# Provider Health

UsagePossible checks whether the providers you use are working, so you know when a gap in your
usage or a failing collection is theirs rather than yours.

## How it is checked

Every 5 minutes, each provider with an account that is not paused is checked:

- **With a status page**: UsagePossible reads its Statuspage status (`/api/v2/status.json`) and
  shows **Operational**, **Degraded** (minor problems or maintenance) or **Outage** (major or
  critical problems).
- **Without one**: its health comes from collections. When every account at the provider fails
  with a server or network error, it is **Degraded**; while any account collects, or the failures
  are your own (a wrong key, for example), it is **Operational**.

A status page that cannot be read changes nothing: the last known status stays, with the reason it
could not be read.

## The banner

While a provider you use is degraded or in an outage, every page shows a banner with the provider,
since when and the provider's description, for every user, with a **Status page** link when the
provider has one. It goes as soon as the provider recovers.

You can close it with **×**. That hides this incident in your browser only; it shows again if the
status changes (degraded to outage, or back) or a new incident starts. Alerts and notifications are
not affected.

## Being told

Run directly on a computer (the desktop app, or the server outside a container), UsagePossible also
pops up a system notification on that computer when a provider becomes degraded, goes down or
recovers. It follows the **Provider health** alert rule: turn the rule off to stop them.

A change of status raises a provider health alert, and its message goes to the channels with
**Provider health changes** on (see [Notifications](Notifications)). An outage is Critical. A
recovery is sent too, and is resolved at once. When the provider has a status page, the message ends
with `Status page: <address>`, and the alert links to it on the Alerts page.

## Setting the health source

Under **Setup › Channels › Provider health**, select **Set source** beside a provider and enter the
address of its status page, which must start with `https://`. It is read at once: if it cannot be
read, nothing is saved and the page says why. Save an empty address to take health from collections
again. **Check now** checks every provider at once.
