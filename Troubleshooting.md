# Troubleshooting

## The browser says the connection is not private

The server makes its own certificate. Choose **Advanced** and continue, or give it your own with
`USAGEP_TLS_CERT` and `USAGEP_TLS_KEY` (see [Installing](Installing#the-certificate)).

## I can't find the setup code

It is printed in the server's log when it starts with no sign-in yet: the container's **Logs** tab
in Docker Desktop, or `docker logs usagepossible`. Once the sign-in exists, no code is printed.

## The container stops at once

Its log (`docker compose logs usagepossible`) says why. A variable with a wrong value is reported by
name, all of them at once; fix them and start it again.

Without the key that encrypts saved credentials, given as a secret, it says "UsagePossible will not
start without the key" and shows how to give one; if the volume holds `/data/keyring.key` from an
earlier version, it shows how to move that key into the secret instead. See
[Installing](Installing#the-encryption-key). "The key file ... cannot be read" means the secret is
not mounted where `USAGEP_KEY_FILE` says, or the container's user (65532) may not read it.

## The Linux desktop app says its key is sealed with the desktop keyring

The key file is sealed with a key in your desktop keyring, and the keyring could not be reached:
sign in to the desktop session, unlock the keyring (GNOME Keyring or KWallet) and start the app
again. If the keyring no longer holds `UsagePossible` › `credential-key-wrap`, for example after its
password was reset, the saved credentials cannot be opened: restore a backup that includes the key,
or move the data folder aside and set the app up again.

## Where are the logs?

In the data folder's `logs` folder, one file per day: `/data/logs` in the container,
`%APPDATA%\usagepossible\logs` on Windows and `~/.config/usagepossible/logs` on Linux. The server
also writes its log to standard error, which `docker logs` shows.

## I forgot my password

Another admin resets it on **Setup › Users**. If you are the only admin, stop the server and run
`usagepossible reset-password <user name>` on the host (with the container,
`docker compose run --rm usagepossible reset-password <user name>`); see
[Users and Sign-in](Users-and-Sign-in#forgotten-passwords). It says "Another UsagePossible instance
is using the data folder" while the server is still running: stop it first.

## Backing up

Use **Settings › Backup and data** (see [Backup and Restore](Backup-and-Restore)). If you copy the data folder
yourself instead, stop UsagePossible first and keep `usagepossible.db` with its key (`keyring.key`
on the desktop, the secret on the server): neither is any use without the other.


## A restore was refused

Nothing was changed. The message says why: a wrong or missing passphrase, a file that is not a
UsagePossible backup (or is a SpendRate one), a backup from a newer version (update first), or, for
the `restore` command, a data folder that already holds a database (restore into an empty one, or
use **Settings › Backup and data** instead).

## Saved credentials say "needs re-entry"

They came from a backup restored without the key that encrypted them. Enter each again on its
account or channel. Next time, include the key in the backup.

## Still stuck

Email support@devpossible.com with what you did, what you expected and what happened, and the log
lines from that time. Never send your license key, API keys or passwords.
