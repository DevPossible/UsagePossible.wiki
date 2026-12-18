# Installing

UsagePossible runs best as a web server that is always on, so it can collect usage and send alerts
around the clock. The desktop app has the same features, and suits a single user trying it out.

## Container

The image `devpossible/usagepossible` runs on Linux amd64. Its data lives in the `/data` volume. The
key that encrypts saved credentials is kept apart from it, as a secret you give the container: the
container does not start without one (see [The encryption key](#the-encryption-key)).

First make the key, once, in the folder you run Docker from:

```sh
openssl rand -base64 32 > usagepossible.key
```

Keep a copy in your password manager. Without it, saved credentials cannot be recovered.

### With Docker Desktop

1. Search for `devpossible/usagepossible` in Docker Desktop and pull it.
2. Select **Run** and open **Optional settings**:
   - **Container name**: `usagepossible`.
   - **Host port**: `8443`. Left empty, the container runs but no browser can reach it.
   - **Volumes**: host path `usagepossible-data`, container path `/data`. Name the volume: left
     empty, Docker makes an unnamed one, and replacing the container to update starts you again
     from nothing. Add a second: host path the full path of `usagepossible.key`, container path
     `/run/secrets/usagepossible-key`.
   - **Environment variables**: `USAGEP_KEY_FILE` = `/run/secrets/usagepossible-key`.
3. Select **Run**, then open the container's **Logs** tab. It shows a setup code.
4. Open <https://localhost:8443>, accept the certificate (see below) and enter the code.

### From the command line

```sh
docker run -d --name usagepossible --restart unless-stopped \
  -p 127.0.0.1:8443:8443 -v usagepossible-data:/data \
  -v "$PWD/usagepossible.key:/run/secrets/usagepossible-key:ro" \
  -e USAGEP_KEY_FILE=/run/secrets/usagepossible-key \
  --cap-drop ALL --security-opt no-new-privileges \
  devpossible/usagepossible:latest
docker logs usagepossible
```

### With Docker Compose

Save this as `compose.yaml` beside `usagepossible.key` and run `docker compose up -d`, then
`docker compose logs usagepossible` for the setup code:

```yaml
services:
  usagepossible:
    image: devpossible/usagepossible:latest
    container_name: usagepossible
    restart: unless-stopped
    ports:
      - "127.0.0.1:8443:8443"
    environment:
      - TZ=America/Chicago
      - USAGEP_KEY_FILE=/run/secrets/usagepossible-key
    secrets: [usagepossible-key]
    volumes:
      - usagepossible-data:/data
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
volumes:
  usagepossible-data:
    name: usagepossible-data
secrets:
  usagepossible-key:
    file: ./usagepossible.key
```

`127.0.0.1:8443` serves this computer only. To reach it from other computers, publish the port on
your network address instead.

### The certificate

The server serves HTTPS with a certificate it makes for itself and keeps in its data folder, so a
browser warns you the first time: choose **Advanced** and continue. To use your own certificate,
mount it and set `USAGEP_TLS_CERT` and `USAGEP_TLS_KEY` to its files.

### Environment variables

| Variable | Default | What it does |
| --- | --- | --- |
| `USAGEP_DATA_DIR` | `/data` in the image | The data folder. An absolute path. |
| `USAGEP_LISTEN` | `:8443` in the image, `127.0.0.1:8443` otherwise | The address the server listens on. |
| `USAGEP_TLS_CERT`, `USAGEP_TLS_KEY` | not set | Your own certificate and key, set together. |
| `USAGEP_ADMIN_USERNAME`, `USAGEP_ADMIN_PASSWORD` | not set | Makes the sign-in on the first start instead of asking for the setup code. The username defaults to `admin`. Ignored once the sign-in exists. |
| `USAGEP_KEY_FILE` | required in the container | A file holding the key that encrypts saved credentials (32 random bytes in base64), such as a container secret. An absolute path outside the data folder (see [The encryption key](#the-encryption-key)). |
| `USAGEP_KEY` | not set | The key itself. Refused in the container, whose environment `docker inspect` shows: use `USAGEP_KEY_FILE` there. Set this or `USAGEP_KEY_FILE`, not both. |
| `USAGEP_ALLOW_LOCAL_SECRETS` | not set | Set to `false` to forbid storing secrets in UsagePossible's own encrypted store. |
| `USAGEP_CA_FILE` | not set | A PEM file of certificate authorities to trust for outgoing HTTPS besides the system's, such as one your proxy signs with. An absolute path. |
| `USAGEP_NOTIFICATIONS` | not set | Set to `false` to stop the notifications UsagePossible shows on the computer it runs on (provider outages and recoveries). |
| `USAGEP_LOG_LEVEL` | `Information` | The log level on a new install: `Verbose`, `Debug`, `Information`, `Warning`, `Error` or `Fatal`. |
| `USAGEP_PUBLIC_URL` | not set | The address people open the server at, such as `https://usage.example.com`, so a report emailed as a link opens there (see [Notifications](Notifications#reports-as-a-link)). Without it, reports are attached. An `http` or `https` address. |
| `TZ` | `UTC` | Your time zone, for when days and months start. |

Everything else is set in the app.

### The encryption key

Saved credentials (provider keys, channel passwords, the agent's key) are encrypted with one key.
Without it they cannot be recovered, and a backup restored elsewhere cannot open them.

**In the container** the key is always a secret, never a file in the data volume, so a copy of the
volume or of a backup does not carry it. Give it as a file named by `USAGEP_KEY_FILE`, as the
examples above do. Without one the container stops at once, and its log says how to give it. It also
refuses `USAGEP_KEY`, because the container's environment is shown by `docker inspect`, and a
`USAGEP_KEY_FILE` inside the data folder. Any way of mounting a file works the same:

- **Compose**: a secret from a file, as above, or from a variable, so the key comes from your
  password manager. The repository's `.env.op` holds the 1Password reference; `op inject -i .env.op
  -o .env` fills it in:

  ```yaml
  secrets:
    usagepossible-key:
      environment: USAGEP_KEY
  ```

- **Kubernetes**: mount a Secret as a volume and set `USAGEP_KEY_FILE` to the file in it.

The container runs as user 65532, which must be able to read the file. The one `openssl` makes above
is readable; a file only its owner may read is not, unless 65532 owns it.

A backup never includes a configured key: keep it where it is configured. Restoring a backup that
includes its own key encrypts its credentials again with the configured key.

An earlier version kept the key in the volume as `/data/keyring.key`. The container then refuses to
start, and its log shows how to move that key into a secret:

```sh
docker cp usagepossible:/data/keyring.key keyring.key && base64 -w0 keyring.key > usagepossible.key && rm keyring.key
```

Once it starts with the same key as a secret, it deletes `/data/keyring.key`. A file holding another
key is left alone and named in the log. Saved credentials open only with the key they were saved
with, so never make a new key for an existing server. A key that is not 32 bytes stops the server
from starting.

**On the desktop and on a Windows server** the app makes the key on its first start and keeps it in
the data folder as `keyring.key`. The log says so once, with the file's path, and so does the first
page after you sign in. Keep a copy with your backups, or include it in a backup under a passphrase
(Settings, Backup). On Windows the file is sealed to the Windows account that runs UsagePossible.
On the Linux desktop it is sealed with a key kept in your desktop keyring (GNOME Keyring or KWallet,
as `UsagePossible` › `credential-key-wrap`), so a copy of the folder alone opens nothing. The app
then needs the keyring unlocked to start, as it is once you sign in to the desktop; if that keyring
entry is lost, restore a backup that includes the key. Without a keyring the app still starts, with
the file protected only by its permissions, warns in its log, and seals the file the next time the
keyring answers. `USAGEP_KEY_FILE` or `USAGEP_KEY` keeps the key elsewhere instead.

The server is published as this container image; the Windows and Linux downloads below are the
desktop app.

## Desktop app

Download the [latest release](https://github.com/DevPossible/UsagePossible/releases/latest):

| System | File |
| --- | --- |
| Windows 10 and 11, x64 | `UsagePossible-Windows-x64.msi` |
| Debian 13, Ubuntu 24.04 or newer | `UsagePossible-Debian-amd64.deb` |
| Fedora | `UsagePossible-Fedora-x86_64.rpm` |

Check a download against `SHA256SUMS`. The desktop app keeps its data in your user profile's config
folder (`%APPDATA%\usagepossible` on Windows, `~/.config/usagepossible` on Linux).

## Updating

- **Container:** pull the new image, remove the old container and run the new one with the same
  volume. With compose: `docker compose pull`, then `docker compose up -d`.
- **Desktop:** the title bar shows **Update to x.y.z** when a release is out. The app checks shortly
  after it starts and every six hours; opening **About** checks again at once, and so does **F2**. On
  Windows and on the Debian and Fedora packages, the app downloads it, checks its signature and
  installs it; the system asks for your password.
