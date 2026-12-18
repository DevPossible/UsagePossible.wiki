# UsagePossible

UsagePossible keeps track of what your AI subscriptions and API accounts cost and how much of each
plan's limits you have used, and warns you before a budget or a limit is reached. It runs as a web
server on a host or in a container, which is the main way to use it, or as a desktop app for Windows
and Linux. This wiki explains how to install it and set it up.

## What it does

- Track spend and usage across AI subscriptions and API accounts in one place.
- Show how much of each plan's limits you have used.
- Alert you before a budget or a limit is reached.
- Keep budgets, and report spend and usage over time.
- Let an AI agent read your usage over MCP, if you allow it.

Connect only accounts you own or are authorized to manage.

## Start here

1. [Install UsagePossible](Installing) in a container or as a desktop app.
2. Follow [Getting Started](Getting-Started) for the first run.

## The Dashboard

The app opens on the **Dashboard**, which answers "does anything need a look?" on one page. Admins and
viewers see the same figures.

- **Needs attention** (admins only) comes first: accounts whose collection is failing, credentials a
  restore could not open and that must be entered again, policies you or the agent recorded that have
  not been checked within the review period (the ones shipped with the app are updated by new releases
  and are not listed here), and agent proposals waiting for approval. Each links to the page that fixes it.
- **This month so far**: spend this month (plan fees spread over their term plus usage charges, in
  your currency), the projected month end, and a bar against your budget for everything, amber from
  80 percent and red from 100. With no budget for everything, it says so.
- **Open alerts**: up to eight, the most severe first, with a link to [Alerts](Alerts).
- **Plans right now**: a card per account with its status, provider, this month's spend, the money
  or credits it has left, and each current limit window as a bar, amber from 80 percent and red from 95, with when it resets in your
  time zone ("resets Wed 14:00 (76hrs)"). A window that regenerates shows how much is available
now, counting what it has regained since it was read, when its [policy](Policies) gives the limit
and the regain rate ("40 of 1000 credits available"). Paused accounts entered by hand are left out. An admin can
  **Refresh now** an account collected on a schedule, to collect it at once.

Balances show by default. Turn them off for everyone under **Settings › General**, or for one
account under its **Setup** page.

The Dashboard updates by itself when a collection finishes, an alert is raised or resolved, or a provider's
health changes. With no accounts yet, an admin is offered to **Onboard with the agent**, which opens
the [agent panel](Assistant#onboarding-an-account) and asks it to help add the first account, or to
add one by hand.

## All pages

| Page | What it covers |
| --- | --- |
| [Installing](Installing) | The container, Windows, Debian and Fedora; updating. |
| [Getting Started](Getting-Started) | First run, the setup code, and finding your way around. |
| [Alerts](Alerts) | What raises an alert, snoozing, and the alert rules. |
| [Settings](Settings) | Window options, the license, agent access and the password. |
| [Free and Licensed](Free-and-Licensed) | The free edition and what a license adds. |
| [Troubleshooting](Troubleshooting) | Common problems and where the logs are. |
