# Security and privacy

What tsmon does to keep your tailnet's data to itself, and the two things you still need to do yourself.

## Sign-in

- Everything needs an account except the sign-in page, the first-run setup page (until the first account exists), their stylesheets, and the logo and app manifest used for the home screen. Those public files contain no data about your network. Passwords are at least 12 characters and stored only as scrypt hashes.
- The first account is created on a setup page that needs a one-time code. The code is printed only in the container log, so nobody else on your network can claim the dashboard first.
- An address is locked out for 15 minutes after 5 wrong attempts, and an account after 10 wrong attempts from anywhere.
- Sign-ins survive restarts. Session tokens are stored only as hashes. Changing your password signs out your other devices, and **Settings → Account** can sign you out everywhere.
- Accounts are viewers or admins. Only admins can reset stats or manage users, and the server checks this on every request, so a role change applies at once. There is always at least one admin.

## Passwords never leak

- Forms always use POST, and every form answers with a redirect. A password never appears in a URL, a page, a header or the browser's history, so Back or Reload can't send it again.
- Unexpected errors are logged by type only, never with their message or the request's data.
- The test suite checks all of this on every form and failure path.

## Privacy

- Viewers see Tailscale display names, never login emails. Emails are not stored, logged or sent to the browser.
- Peers' public IP addresses are hidden.
- To show either, set `SHOW_EMAILS` or `SHOW_PUBLIC_IPS` to `true`.

## Web hardening

- Every form and the reset button carry a per-session token, and requests from other websites are refused.
- A strict Content-Security-Policy only allows the page's own scripts. Pages can't be framed.
- A Host allowlist (`ALLOWED_HOSTS`) blocks DNS-rebinding attacks.
- Slow or excessive connections are cut off.

## Container

- No Docker socket: tsmon reads Tailscale's status through Tailscale's own socket, as a normal user, which Tailscale limits to read-only. The socket sits in a folder only root and tsmon can open.
- Runs as user 1000. The filesystem is read-only except `/data`, and every Linux capability is dropped except `NET_ADMIN`.
- Only the `conntrack` program can use `NET_ADMIN`, to read the connection table. tsmon itself runs with no capabilities.
- CPU, memory and process limits are set, and logs are size-capped.
- Data files are readable only by the tsmon user.

## What you still need to do

- tsmon serves plain HTTP, so passwords cross your LAN unencrypted. For HTTPS, put it behind a reverse proxy with a certificate and set `COOKIE_SECURE=true`.
- Once the first account exists, remove `TSMON_PASSWORD` from your `.env`. Anyone with Docker access can read it with `docker inspect`.
