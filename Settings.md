# Settings

Open **Setup › Settings** (admins only). It has four tabs.

## General

- **Install currency (ISO code)**: every amount is shown in this currency, converted at the
  European Central Bank's daily rate. Three letters, such as USD, EUR or GBP.
- **Keep raw provider responses (days)**: used to re-process usage after a fix. Usage itself is
  kept forever. To keep raw responses longer, include them in a backup or a data download.
- **Flag a policy for review after (days)**.

Where each provider's health is read from is set on the Channels page, under
**Setup › Channels › Provider health** (see [Provider Health](Provider-Health#setting-the-health-source)).

Saving is recorded in the [audit log](Users-and-Sign-in#the-audit-log).

## Backup and data

Makes a backup, with or without the key that opens saved credentials and the raw provider
responses, restores one, and downloads the collected data as CSV files. It also shows how many raw
responses are kept and how much space they take. See [Backup and Restore](Backup-and-Restore).

## MCP

Lets an AI agent read and, if you allow it, change what UsagePossible holds. Saved secrets are never
given to it.

- **Desktop:** the page shows the configuration to add to your agent; the agent starts
  `usagepossible mcp` itself. Turn on **Read only** to let it look but not change anything.
- **Server:** create a token for each agent, with a name (such as `laptop`) and a role: **Viewer**
  can only read, **Admin** can also change things. Point the agent at `https://<server>:8443/mcp`
  with the token as a bearer token. The token is shown once; copy it then. It works for 90 days,
  and **Revoke** stops it at once. The list shows when each token was last used.

## App

### Window (desktop only)

- **Start UsagePossible when I sign in**: starts it in the notification area, or minimized where
  there is none. Your system keeps this choice, so turning the app off in Windows' Startup apps
  turns this switch off too.
- **Keep running in the notification area when the window is closed**: UsagePossible collects usage
  and sends alerts only while it runs. Quit it from its icon's menu.
- **Minimize to the notification area**.

The two notification-area options need a desktop that shows such icons. On GNOME, install the
AppIndicator extension.

### License

Enter a license key to activate it on this computer, or remove it to move it to another. See
[Free and Licensed](Free-and-Licensed).

Your password and two-step sign-in are on your profile, not here: see
[Users and Sign-in](Users-and-Sign-in#your-profile).
