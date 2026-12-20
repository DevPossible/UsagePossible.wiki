# Backup and Restore

**Settings › Backup and data** makes a backup, restores one, and downloads the collected data. Only
admins see it.

## What a backup holds

A backup is a zip file named `usagepossible-backup-<date>-<time>.zip` (UTC) with:

| File | What it is |
| --- | --- |
| `usagepossible.db` | The database: accounts, plan terms, usage, policies, budgets, alerts, channels, reports, settings, users and the audit log. Saved credentials stay encrypted in it. |
| `settings.json` | The window settings, when there are any. |
| `keyring.key.wrapped` | Only when you include the key: the key, encrypted with your passphrase. |
| `raw.db` | Only when you include them: the raw provider responses, as received. |
| `manifest.json` | The backup's format version, when it was made, whether it holds the key and the raw responses, and the UsagePossible version that made it. |

Raw provider responses are left out unless you turn on **Include the raw provider responses**. They
are what each collection received, and UsagePossible deletes them after the days set under
**Settings › General**; include them to keep them longer, so a later fix can be applied to old
collections (see [Collection and Metrics](Collection-and-Metrics#raw-responses)). They can make the
backup much larger: the tab shows how many are kept and how much space they take.

The backup is taken while UsagePossible keeps running and collecting; there is no need to stop it.

## The key

Saved credentials (API keys, channel secrets, the agent's key) are encrypted with this
installation's key. The container is given it as a secret (see
[Installing](Installing#the-encryption-key)); the desktop app keeps it in `keyring.key` in the data
folder: `%APPDATA%\usagepossible\keyring.key` on Windows and `~/.config/usagepossible/keyring.key` on
Linux. The Backup tab shows where it is. **Without the key, saved credentials cannot be recovered**:
they have to be entered again.

A key given as a secret is never in a backup: keep it where it is configured. Otherwise a backup
leaves the key out unless you turn on **Include the key, protected by a passphrase**. Then
the backup does not start until you enter a passphrase of at least 12 characters, and the key in it
is encrypted with it (PBKDF2-SHA256 with 600,000 iterations, then AES-256-GCM). The passphrase is
not stored anywhere: keep it with your passwords, apart from the backup.

On Windows `keyring.key` is itself protected for your Windows account, and on the Linux desktop
sealed with your desktop keyring, so a copy of the file does not work on another computer or for
another user. To move to another computer, include the key in the backup.

## Making a backup

1. Open **Settings › Backup and data**.
2. To include the key, turn on the switch and enter a passphrase.
3. To include the raw provider responses, turn on their switch.
4. Select **Download backup** (server) or **Save backup** (desktop).

The server sends the file to your browser; the link works once, for you, for ten minutes. The
desktop saves it in your Downloads folder. Each backup is recorded in the audit log, with whether it
includes the key and the raw responses.

## Downloading the data

**Download data** (server) or **Save data** (desktop) makes `usagepossible-data-<date>-<time>.zip`
(UTC), delivered the same way as a backup, with what UsagePossible collected:

| File | What it is |
| --- | --- |
| `accounts.csv` | Each account: id, name, provider, collection mode, status and when it was added. |
| `collections.csv` | Each collection: when, how, whether it worked, the error, the plan seen and its raw response. |
| `metrics.csv` | Every metric collected, with its time, key, model, value, unit, kind, measure and period. |
| `raw-responses.jsonl` | When **Include the raw provider responses** is on (the default): one kept response per line, oldest first, with its account, time, status, request and body. |

Columns use the names they are stored under: money in minor units (cents), times in UTC. Key-like
text, such as an API key a provider echoed, is replaced with `[secret removed]`. The download holds no
credentials, users or settings, and cannot be restored: make a backup for that. Each download is
recorded in the audit log.

## Restoring in the app

Use this to go back to a backup on the same installation, or to move an installation onto one that
is already set up.

1. Open **Settings › Backup and data › Restore** and choose the backup file.
2. If the backup includes the key, enter its passphrase.
3. Select **Check and restore**.

UsagePossible checks the whole file first: that it is a UsagePossible backup, made by this version
or an earlier one, that the passphrase opens the key, and that the database is whole. **Nothing
changes if any check fails**; a wrong passphrase can be typed again without uploading the file again.

When the checks pass the restore waits for a restart, so nothing is replaced under a running app:

- **Server**: restart it, for example `docker compose restart usagepossible`.
- **Desktop**: quit UsagePossible (from its notification-area icon if it keeps running there) and
  open it again.

As it starts, UsagePossible swaps the backup in before it opens anything. The files it replaced
(the database, `raw.db` and, when the backup brings its own, the key) are kept in a
`before-restore-<date>-<time>` folder in the data folder; delete it once you are happy. Anything
changed between the restore and the restart is replaced too. A backup that holds raw responses brings
them back; one that does not starts with none. **Cancel the restore** on the tab
drops a restore that is waiting.

A server given its key as a secret keeps that key: a backup's own key is used only to open the
backup's credentials, which are encrypted again with the server's key. No key file is written.

Restoring signs everyone out, and the users are the backup's: sign in with an account that is in it.

### A backup without the key

Restored into the installation that made it, or into a server given the same key as a secret,
everything opens. Restored anywhere else, the saved credentials cannot be opened, and UsagePossible
says how many and deals with them at once rather than failing later:

- each saved credential is marked **needs re-entry**: enter it again on its account or channel;
- secret settings are cleared: set them again;
- two-step sign-in is turned off for the users whose authenticator key cannot be opened: they set it
  up again from their profile.

## Restoring on a new host

To set up a new server from a backup, restore it before UsagePossible first starts, into an empty
data folder. The passphrase is read from a file (or the `USAGEP_BACKUP_PASSPHRASE` variable), never
from the command line:

```sh
usagepossible restore usagepossible-backup-2026-03-15-1000.zip --passphrase-file passphrase.txt
```

With the container, into a new volume, given the key the server will run with:

```sh
docker run --rm -v usagepossible-data:/data -v "$PWD:/backup:ro" \
  -v "$PWD/usagepossible.key:/run/secrets/usagepossible-key:ro" \
  -e USAGEP_KEY_FILE=/run/secrets/usagepossible-key \
  devpossible/usagepossible restore /backup/usagepossible-backup-2026-03-15-1000.zip \
  --passphrase-file /backup/passphrase.txt
```

then start the container as usual (see [Installing](Installing)). It refuses, and writes nothing,
when the data folder already holds a database, the passphrase is missing or wrong, or the file is
not a UsagePossible backup. What it prints depends on the key:

- **The container, a backup with the key**: `Restored the database. Its saved secrets are encrypted
  again with the configured key; the backup's own key is not kept.`
- **The container, a backup without the key**: the credentials are tried with the configured key;
  those it does not open are dealt with as above.
- **The desktop app, a backup with the key**: `Restored the database and the master key
  (keyring.key).`
- **The desktop app, a backup without the key**: it says to copy `keyring.key` from the old data
  folder before starting.

## SpendRate backups

UsagePossible does not restore SpendRate backups, and says so if given one. Set UsagePossible up
afresh and add the accounts again.
