# tsmon

**See who's on your tailnet right now, and how they're using it.**

tsmon is a small, self-hosted web dashboard for homelabs that run [Tailscale](https://tailscale.com) in Docker.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/dashboard-classic-dark.png">
  <img alt="The tsmon dashboard: a search box and filters above devices grouped by person, with state, last handshake, bandwidth, path, mode and ports. Names and addresses are made up." src="docs/dashboard-classic-light.png">
</picture>

<sub>The people and devices in this screenshot are made up.</sub>

## What you get

- **Who's online**: every device, grouped by person, with its last handshake.
- **Bandwidth**: live speed, plus totals that survive restarts.
- **How they connect**: directly or through a Tailscale relay.
- **What they use**: your exit node ("Full VPN") or only your homelab services ("Split"), and which ports.
- **Search and filters**, six themes, and an icon for your phone's home screen.

It updates every second while the page is open. It's one Python program with no dependencies, and uses about 15 MB of memory.

## Install

You need a Linux server with Docker Compose, and Tailscale running in a container with `network_mode: host`.

These four steps are all you need. For more detail on any of them, see the [full install guide](docs/INSTALL.md).

If your user is in the `docker` group, you can leave out `sudo` before `docker`.

### 1. Let tsmon read Tailscale's status

tsmon gets its data from Tailscale's local socket, so the two containers need to share a folder. Create it:

```sh
sudo mkdir -p /opt/tailscale-socket
sudo chown root:1000 /opt/tailscale-socket
sudo chmod 750 /opt/tailscale-socket
```

Then add these two lines to your **Tailscale** container's `compose.yaml`, and keep everything else as it is:

```yaml
services:
  tailscale:
    volumes:
      - /opt/tailscale-socket:/var/run/tailscale        # add this
    environment:
      - TS_SOCKET=/var/run/tailscale/tailscaled.sock    # and this
```

Restart it from that same folder:

```sh
sudo docker compose up -d
```

> [!WARNING]
> This drops every Tailscale connection for a few seconds. If you're connected to the server over Tailscale, switch to your LAN first.

Your Tailscale login, routes and exit node stay as they are, and tsmon can only read. [Why this is safe](docs/INSTALL.md#what-this-changes-in-tailscale-and-why-its-safe)

### 2. Download and configure

```sh
git clone https://github.com/Antonis01/tsmon.git
cd tsmon
cp env.example .env
```

Open `.env` and fill in your own values:

| Setting | What to put there |
|---|---|
| `LAN_IP` | Your server's LAN IP: the address or subnet route you advertise in Tailscale |
| `BIND`, `PORT` | Where the website listens, such as `192.168.1.10` and `8095` |
| `ALLOWED_HOSTS` | Every address you'll type in the browser, separated by commas, such as `192.168.1.10:8095,tsmon.example.lan` |
| `TS_SOCKET_DIR` | The folder from step 1: `/opt/tailscale-socket` |

Leave `TSMON_PASSWORD` empty. You'll choose a password in step 4. The other settings are explained in [compose.yaml](compose.yaml).

### 3. Start it

```sh
mkdir -p data && sudo chown -R 1000:1000 data
sudo docker compose up -d --build
```

Your stats and accounts are saved in `data`, so that's the folder to back up.

### 4. Create your account

Get your one-time setup code from the log:

```sh
sudo docker logs tsmon
```

Then open `/setup` on your tsmon address, such as `http://192.168.1.10:8095/setup`. Enter the code, and pick a username and a password of at least 12 characters. That's it, you're in!

To add people, change your password or pick a theme, open **Settings** from the profile icon at the top right. Every user has the same access.

You can also [add tsmon to your phone's home screen](docs/INSTALL.md#5-add-it-to-your-phones-home-screen-optional).

## Updating

In the `tsmon` folder:

```sh
git pull
sudo docker compose up -d --build
```

Your settings and data are kept. See the [changelog](CHANGELOG.md) for what's new.

## Security and privacy

- **Read-only:** tsmon can't change your Tailscale settings, and it doesn't use the Docker socket.
- **Private by default:** login emails and public IP addresses are hidden.
- **Sign-in required:** only the sign-in and setup pages are public, and they show nothing about your network.
- **Locked down:** the container runs as a normal user with a read-only filesystem.

> [!IMPORTANT]
> tsmon uses plain HTTP, so passwords cross your LAN unencrypted. For HTTPS, put it behind a reverse proxy with a certificate and set `COOKIE_SECURE=true` in `compose.yaml`.

The full list is in [docs/SECURITY-NOTES.md](docs/SECURITY-NOTES.md).

## Troubleshooting

If something isn't working, `sudo docker logs tsmon` is the best place to start. The [troubleshooting list](docs/INSTALL.md#troubleshooting) covers the common error messages.

## Running the tests

```sh
python3 -m unittest discover -s tests
```

GitHub Actions runs these on Python 3.12 and 3.13 for every push and pull request. It also builds the Docker image and checks that it starts with the same restrictions as in `compose.yaml`.

## License

[AGPL-3.0-only](LICENSE). Copyright (C) 2026 Antonis01. tsmon is free software and comes with no warranty.

If you run a modified version for other people, the AGPL asks you to share your changes. Set `SOURCE_URL` in `compose.yaml` to where they are, and every page will link there.
