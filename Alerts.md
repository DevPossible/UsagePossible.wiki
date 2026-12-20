# Alerts

An alert says something needs a look: a plan limit is nearly used, spend is heading past a budget,
an account stopped collecting. UsagePossible checks the alert rules every minute and straight after
each collection, raises an alert when a rule's condition starts to hold, and resolves it when the
condition clears. Everyone can open **Alerts**; only admins snooze, resolve or hide alerts and see
or change the rules.

## What raises an alert

| Kind | When |
| --- | --- |
| **Nearing a limit** | A plan window (the 5-hour window, the weekly limit, ...) reaches the rule's threshold, for example "Claude Max weekly limit is at 82% (≥ 80%); resets Mon 2 Nov 12:00 UTC." |
| **Projected over** | At its current rate a window will be used up before it resets, with the time it will be; or this month's spend, extended to the whole month, would pass a [budget](Budgets), with the day it passes it. |
| **Usage stopped** | An account expected to be in use has shown no new usage for its stoppage threshold (6 hours unless the account sets its own). While its provider reports an outage the alert is held. |
| **Collection failing** | Collection for an account keeps failing, with the error; it says when the provider reports an outage too. |
| **Budget passed** | This month's spend is above a budget. |
| **Renewal due** | A plan renews within its reminder days, with the price and how much of its allowance you used recently. |
| **Credits expiring** | Prepaid credits with a balance left expire within their reminder days. |
| **Provider health** | A provider reports an outage or degraded service (see [Provider Health](Provider-Health)). |

An alert is raised once for its condition, and is not raised again while it is open; a higher
threshold passed is a new alert. When a window resets or a new month starts, the condition is new.

## The alerts list

The list shows the open alerts, newest first, with their severity (Info, Warning or Critical), the
message, whether it was sent to your [notification channels](Notifications), and its state.
A provider health alert has a **Status page** link to the provider's status page, when it has one.
Turn on **Show resolved and hidden** to add hidden alerts and the alerts resolved in the last 30 days.

An admin can act on an open alert:

- **Snooze** it for 1, 4 or 24 hours: if its condition returns in that time it is not sent again,
  unless it passes a higher threshold.
- **Resolve** it now, for example when you have dealt with it. No resolution message is sent. If its
  condition still holds at the next check (within a minute), a new alert is raised and sent.
- **Hide** it: it stays open but leaves the list, Home and the open count, and is not sent again
  until its condition clears. Then it resolves quietly. Use this for something you know about and
  can't fix yet.

## Alert rules

A new install starts with these rules, all for every account:

| Rule | Severity |
| --- | --- |
| Nearing a limit at 80% | Warning |
| Nearing a limit at 95% | Critical |
| Projected over | Warning |
| Usage stopped | Warning |
| Collection failing | Warning |
| Budget passed | Critical |
| Renewal due | Info |
| Credits expiring | Warning |
| Provider health | Info |

An admin can change a rule's threshold (nearing-limit rules, 1 to 100 percent), a projected-over
rule's projection period (the last so many hours whose readings set the rate; blank uses every
reading since the window last reset), its severity,
whether a resolution is announced on the channels, and switch it off or on. Each change saves at
once, is written to the audit log, and the rules are checked again straight away.

**Add a rule** for every account or for one account. An account's own rule of a kind replaces the
rule for every account of that kind, so one account can warn at 70 percent while the rest warn at
80. Budget and provider health rules are always for every account. A rule can be deleted; the last
provider health rule cannot, so switch it off instead.
