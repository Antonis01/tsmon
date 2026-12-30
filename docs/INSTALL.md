# Installing tsmon

tsmon needs a Linux server with Docker and Docker Compose, and Tailscale running in a Docker container with host networking (`network_mode: host`). That's the container that routes your LAN and, if you use one, acts as the exit node.

The commands below use `sudo`. Leave it out if your user is in the `docker` group.

- [1. Share Tailscale's socket with tsmon](#1-share-tailscales-socket-with-tsmon)
- [2. Get tsmon and configure it](#2-get-tsmon-and-configure-it)
- [3. Create the data folder and start](#3-create-the-data-folder-and-start)
- [4. Create your account](#4-create-your-account)
- [5. Add it to your phone's home screen (optional)](#5-add-it-to-your-phones-home-screen-optional)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)

## 1. Share Tailscale's socket with tsmon

tsmon reads Tailscale's status from tailscaled's local control socket. By default the Tailscale container keeps that socket in `/tmp` inside the container, where nothing else can reach it. You tell it to put the socket in a folder, and share that folder with tsmon.

**Create a private folder for the socket** on the host. Only root (Tailscale) and user 1000 (tsmon) can open it:

```sh
sudo mkdir -p /opt/tailscale-socket
sudo chown root:1000 /opt/tailscale-socket
sudo chmod 750 /opt/tailscale-socket
```

Any path works. Pick one that isn't wiped on reboot (not under `/run` or `/var/run`), so the permissions stay.

**Add two lines to your Tailscale container's `compose.yaml`:** one under `environment:` and one under `volumes:`. Keep everything already there. For example:

```yaml
services:
  tailscale:
    image: tailscale/tailscale:latest
    network_mode: host
    # ... your existing cap_add, devices, etc. stay as they are ...
    volumes:
      - ./state:/var/lib/tailscale                         # existing
      - /opt/tailscale-socket:/var/run/tailscale           # add: shares the socket folder
    environment:
      - TS_STATE_DIR=/var/lib/tailscale                    # existing
      # ... your other existing TS_* settings ...
      - TS_SOCKET=/var/run/tailscale/tailscaled.sock       # add: puts the socket in that folder
```

**Restart Tailscale and check the socket appeared:**

```sh
sudo docker compose up -d                      # in the Tailscale stack's folder
sudo ls -l /opt/tailscale-socket/tailscaled.sock
```

Your login, routes and exit node are kept, because they live in Tailscale's state folder.

Restarting Tailscale drops every Tailscale connection for a few seconds. If you're connected to the server over Tailscale (SSH, for example), connect over your LAN for this step instead.

### What this changes in Tailscale, and why it's safe

- `TS_SOCKET` only moves the control socket to a file path. It opens nothing on the network, and nothing else about Tailscale changes.
- tailscaled itself lets anyone who can open the socket read status, but only root can change settings. tsmon runs as user 1000, so it can only read.
- The folder's permissions (`750`, group 1000) decide who can open the socket. Other users and containers on the host can't even read your tailnet's status.
- You can still run `tailscale` commands inside the Tailscale container as before. They now find the socket in its standard place.

To check that tsmon really can't change Tailscale settings, try a harmless write as user 1000. It should print `403`:

```sh
sudo -u '#1000' curl -s -o /dev/null -w '%{http_code}\n' --unix-socket /opt/tailscale-socket/tailscaled.sock \
  -X POST 'http://local-tailscaled.sock/localapi/v0/debug?action=rebind'
```

## 2. Get tsmon and configure it

```sh
git clone https://github.com/Antonis01/tsmon.git
cd tsmon
cp env.example .env
```

Edit `.env`. It holds your own addresses and is never committed to git:

| Setting | What it is |
|---|---|
| `LAN_IP` | Your homelab's LAN IP: the address or subnet route you advertise in Tailscale. Required. |
| `BIND`, `PORT` | Address and port the website listens on, e.g. your LAN IP and `8095` |
| `ALLOWED_HOSTS` | Names the site answers to, comma-separated: the `IP:port`, plus any name your browser or reverse proxy uses (no port for 80/443), e.g. `192.168.1.10:8095,tsmon.example.lan`. Requests for other names get "Unknown host". |
| `TS_SOCKET_DIR` | The socket folder from step 1, e.g. `/opt/tailscale-socket` |
| `TSMON_PASSWORD` | Optional, see step 4 |

Other settings, like sample intervals, privacy switches, session length and HTTPS cookies, are in [compose.yaml](../compose.yaml) with comments. If you use HTTPS through a reverse proxy, set `COOKIE_SECURE=true` there.

## 3. Create the data folder and start

tsmon runs as user 1000, so its data folder must belong to that user:

```sh
mkdir -p data && sudo chown -R 1000:1000 data
sudo docker compose up -d --build
```

The `data` folder holds the saved stats, the accounts (password hashes, never passwords, plus each user's appearance settings) and sign-in sessions. Back it up if you want to keep them.

## 4. Create your account

There are no accounts at first. Create the first one in either of these ways.

**With the setup page** (recommended):

1. Get the one-time setup code from the log:

   ```sh
   sudo docker logs tsmon
   ```

   Look for `no accounts yet: open /setup and enter setup code 1a2b3c4d`. The code changes each time tsmon restarts until the first account exists.

2. Open `http://<BIND>:<PORT>/setup` (or your proxy's address), enter the code, and choose:
   - a username: letters, digits and `. _ - @`, up to 64 characters
   - a password: at least 12 characters

3. You're signed in. The setup page closes for good once an account exists.

**With `.env`:** put `TSMON_PASSWORD=` followed by a password of at least 12 characters in `.env` before the first start. It creates an account named `admin`; to use another name, set `TSMON_USERNAME` in `compose.yaml`. Once you've signed in, delete the `TSMON_PASSWORD` line and run `sudo docker compose up -d` again, because anyone with Docker access can read it with `docker inspect`. A password shorter than 12 characters is ignored, and the setup page is used instead.

**After that:**

- Sign in at `http://<BIND>:<PORT>/` with your username and password.
- The profile icon (top right) opens **Settings** and **Sign out**.
- **Settings → Account** is where you change your password, and sign out everywhere. Admins can also add or remove users there and change their roles.
- There are two roles. **Viewers** see the dashboard and change only their own settings. **Admins** can also reset stats and manage users. The first account is an admin, and new users are viewers unless you tick **Make them an admin**.
- **Settings → Appearance** picks a theme: Classic (light or dark, following your device), OLED black, White, Gruvbox light, Gruvbox dark or Catppuccin Macchiato. It can also **disable animations** on every page. Both are saved to your account, so they follow you to every device. The sign-in page uses the theme last used in that browser.
- Forgotten all passwords? Stop tsmon, delete `data/users.json` and `data/sessions.json`, start it again, and use a new setup code. Saved stats are kept.

## 5. Add it to your phone's home screen (optional)

tsmon can be installed as an app with its own icon. It then opens full screen, without the browser's address bar.

- **iPhone / iPad (Safari):** Share → **Add to Home Screen**. The app keeps its own sign-in, separate from Safari, so sign in once more inside it.
- **Android (Chrome):** ⋮ → **Add to Home screen** (or **Install app**). Chrome only opens it as a full-screen app when tsmon is served over **HTTPS**, for example behind a reverse proxy. Over plain `http://` it's added as a shortcut that opens in a normal browser tab.

## Updating

```sh
cd tsmon
git pull
sudo docker compose up -d --build
```

Your `.env` and `data` folder are kept. [CHANGELOG.md](../CHANGELOG.md) lists what changed in each version, and the running version is shown at the bottom of every page.

## Troubleshooting

- **"Couldn't read Tailscale status"** on the page: `sudo docker logs tsmon` shows why. Usually the socket isn't there (check `ls -l <TS_SOCKET_DIR>`), `TS_SOCKET_DIR` in `.env` points somewhere else, or the folder isn't readable by group 1000.
- **The container exits saying `/data` isn't writable**: run the `chown` from step 3.
- **"Unknown host"**: add the address you typed in the browser to `ALLOWED_HOSTS` in `.env`, then run `sudo docker compose up -d`.
- **"Cross-site request refused"** when submitting a form: same fix. The log line starting `refused a form from Origin` shows which name to add.
- **Mode and ports show "–"**: they only appear for connections from the last 30 seconds. If they never appear, the container is missing host networking or `NET_ADMIN`, which `compose.yaml` already sets.
- **"Too many wrong attempts"**: wait 15 minutes. Behind a reverse proxy every visitor shares the proxy's address, so one person's mistakes can lock out everyone.