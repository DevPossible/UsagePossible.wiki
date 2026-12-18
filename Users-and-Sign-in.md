# Users and Sign-in

This page is about the **server**. The desktop app has no sign-in: it is yours as the user signed
in to the computer, and you can do everything.

## Roles

- **Viewer**: sees and exports everything on the Dashboard, Spend, Metrics, Accounts, Alerts, Reports,
  Policies and Research, and asks the agent about it.
- **Admin**: also manages accounts, credentials, policies, budgets, channels, users, settings and
  MCP tokens, and reads the audit log.

Pages a viewer cannot use are not in their navigation; opening one by its address says
"This needs an admin".

Viewers need a license (see [Free and Licensed](Free-and-Licensed)). On the free edition everyone
you add is an admin; a viewer made while licensed keeps signing in, and can be made an admin.

## The first admin

The first time the server starts with no users, its log shows:

```
UsagePossible has no users yet. Open it in a browser and enter this setup token to create the first admin: 1A2B3C4D5E6F
```

(`docker logs usagepossible` for the container.) Open `https://<server>:8443`, enter the token,
and choose your user name and a password of at least 12 characters. The token changes every time
the server starts, until the first admin exists.

To skip this, start the server the first time with `USAGEP_ADMIN_USERNAME` and
`USAGEP_ADMIN_PASSWORD` set; they are ignored once a user exists. A server upgraded from a build
with a single sign-in keeps it: that account becomes the first admin.

## Adding people

**Setup › Users** adds a user with a user name (letters, digits and `- . _ @ +`), a password and a
role, changes a role in place, resets a password, and removes users. There is always at least one
admin: the last one can be neither made a viewer nor removed. Changing someone's role, resetting
their password or removing them signs them out at once.

## Signing in

Sign in with your user name and password, and the code from your authenticator app if you turned
two-step sign-in on. After 5 wrong passwords or codes within 15 minutes the account is locked for 15
minutes. A session lasts 8 hours; restarting the server signs everyone out.

## Your profile

Select your name at the top of the window to:

- **Change your password.** Your other browsers are signed out.
- **Turn on two-step sign-in.** Add the key it shows to an authenticator app (TOTP, 6 digits, 30
  seconds), then enter the code the app shows. Turning it off asks for a current code. Viewers can
  do this too.

## Forgotten passwords

**Another admin resets it.** On **Setup › Users**, **Reset password** on the user's row (not on your
own) gives them a temporary password, shown once: pass it on. It signs them out everywhere and lifts
a lockout. When they sign in with it, the sign-in page asks for a new password of their own before
anything else; the temporary password opens nothing by itself. The reset is in the audit log, never
the password.

**You are the only admin and cannot sign in.** Reset your password on the host, against the server's
data folder, while the server is stopped:

```sh
usagepossible reset-password <user name>
```

With the container:

```sh
docker compose stop usagepossible
docker compose run --rm usagepossible reset-password admin
docker compose start usagepossible
```

It prints a temporary password, used as above. Add `--disable-totp` if you lost your authenticator
too: it also turns your two-step sign-in off, to set up again from your profile. The command refuses
while the server is running on the data folder (`USAGEP_DATA_DIR`), and is recorded in the audit log
as done by `host`. Anyone who can run it can already read the data folder, so it gives nothing away.

## The audit log

**Setup › Audit log** lists who did what, newest first: sign-ins and failed sign-ins, lockouts,
users, roles, password resets, two-step sign-in, MCP tokens, backups, restores and settings. Type in the filter to search who, what and
the detail. It never holds a password, key or token.
