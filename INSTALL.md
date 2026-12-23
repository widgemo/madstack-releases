# Installing Madstack

Madstack is a self-hosted developer dashboard. This guide installs the ready-to-run **release package** on a Linux machine (Raspberry Pi OS, Ubuntu, Debian and similar) with systemd. You do not need to build anything.

## What you need

- Linux with **systemd**, and a normal user account (do not run the installer as root).
- **Node.js 20 or newer** (`node -v`).
- **PostgreSQL 15 or newer** and its client tools (`psql`, `pg_dump`). If you already have it, the installer uses it. If you do not, on Debian, Ubuntu and Raspberry Pi OS the installer **offers to install it for you** (see below); you can also install it yourself (`sudo apt install postgresql postgresql-client`). The client tools must **match the server's version** (see "Client tools and the server's version" under backups below): the installer, `madstack-backup`, `madstack-restore` and `madstack-doctor` pick the right ones if they are installed and say plainly what to install if they are not.
- `curl`.

macOS and other systems: unpack the package and follow `README.txt` inside it to start Madstack by hand.

**No GitHub account or token is needed.** The package (and the Docker image) carry the built web app with everything it uses inside, including the Weave view of the inventory graph. Only building Madstack from its source needs one.

## Get the package

Download `madstack-<version>.tar.gz` and `SHA256SUMS` from https://github.com/widgemo/madstack-releases/releases (no account needed) and check them:

```bash
VERSION=0.38.1    # the newest version is at the top of the releases page
curl -fsSLO https://github.com/widgemo/madstack-releases/releases/download/v$VERSION/madstack-$VERSION.tar.gz
curl -fsSLO https://github.com/widgemo/madstack-releases/releases/download/v$VERSION/SHA256SUMS
sha256sum -c SHA256SUMS
tar -xzf madstack-$VERSION.tar.gz
cd madstack-$VERSION
```

## Create a database

**No PostgreSQL yet? (Debian, Ubuntu, Raspberry Pi OS)** Run `./install.sh` and, when it finds no database, it explains what it would do and asks:

```
No PostgreSQL server answers on this machine.
I can install it now with apt (Debian, Ubuntu and Raspberry Pi OS):
  sudo apt-get install postgresql postgresql-client
...
Install postgresql postgresql-client now? [y/N]
```

Answer `y` and it installs PostgreSQL from your system's own packages (about 50 MB, started as a service), asks for your `sudo` password once for that step only, and makes a database user and a database just for Madstack, reachable from this machine only. The default is **no**: nothing is installed unless you say so, and everything else in the installer works without root. To say yes in advance (for a script), add `--install-postgres`; `--dry-run` shows what it would do. Prefer not to? Use a PostgreSQL you already have (below), or run Madstack with Docker.

**Already have PostgreSQL?**

Madstack needs an empty PostgreSQL database and a user for it. Either let the installer do it, or do it yourself:

```bash
sudo -u postgres psql -c "CREATE ROLE heystack LOGIN PASSWORD 'choose-a-password'" -c "CREATE DATABASE heystack OWNER heystack"
```

Your connection address then looks like `postgresql://heystack:choose-a-password@localhost:5432/heystack`. If you have a PostgreSQL account that may create roles, `./install.sh --admin-url postgresql://admin:password@localhost:5432/postgres` creates a role and database named `heystack` with a random password for you.

## Install

```bash
./install.sh
```

It checks your machine, prints one line about the licence (Madstack is free software under the GNU AGPL v3; nothing to accept, and an old `--accept-license` in a script is ignored), asks the port (3001) and whether other computers may connect (default: no), and asks for the database address (typed hidden). Then it writes the settings, creates the database tables, installs a systemd user service called `heystack`, starts it and checks that it answers. At the end it prints:

- the address to open (for example `http://127.0.0.1:3001`),
- a **one-time setup code** to create the first account,
- the **encryption key**, once. **Keep a copy somewhere safe.** It protects the provider tokens Madstack stores, and it is not in database backups: without it a restored database cannot read those tokens. It is also in `~/madstack/config/madstack.env` (only you can read that file).

Open the address, create your account with the setup code, and sign in. Sign-in is on from the start.

To start Madstack at boot even when nobody is logged in, run once: `sudo loginctl enable-linger $USER` (the installer prints this when it is needed).

Useful options (`./install.sh --help` lists all): `--prefix DIR` (default `~/madstack`), `--port N`, `--database-url URL`, `--admin-url URL`, `--allow-network --address http://10.0.0.5:3001`, `--no-service`, `--dry-run` (show what would be done, change nothing).

### Let other computers connect

By default Madstack listens on this machine only. To reach it from another computer, answer yes when asked, or install with `--allow-network --address http://<this-machine>:3001`. Sign-in is on, but anything on your network can then reach the login page, so use a trusted network or put Madstack behind a reverse proxy or tunnel with HTTPS.

## Reach your dev box from anywhere (Cloudflare Tunnel)

By default Madstack answers on this machine only, which is safest. To open it from your laptop elsewhere, and (more important) to let **GitHub's webhooks reach it** so a push to `dev` deploys on its own, Madstack needs a public https address. A Cloudflare Tunnel does that without opening any port on your router. You need a free Cloudflare account and a domain whose DNS is on Cloudflare. (No domain? Tailscale Funnel or ngrok work too: Madstack only needs *some* public https address.)

1. In Cloudflare, open **Zero Trust**, **Networks**, **Tunnels**, **Create a tunnel**, choose **Cloudflared**, name it (for example `heystack`) and save.
2. Choose your system (Debian, and **arm64** for a Raspberry Pi), copy the commands it shows into a terminal on the machine, and run them. They install `cloudflared` and start it as a service. Back on the page, the connector should show **Healthy**.
3. On the **Public hostname** tab add a hostname: subdomain `heystack`, your domain, service **HTTP**, URL `localhost:3001` (use your port). Save. Cloudflare creates the DNS record for you.
4. Tell Madstack its address. Edit `~/madstack/config/madstack.env` and set the two lines below (keep `API_HOST=127.0.0.1`: `cloudflared` connects from the same machine, so nothing else needs to reach Madstack), then `systemctl --user restart madstack`:

   ```
   MADSTACK_ALLOWED_ORIGINS=https://heystack.example.com
   MADSTACK_URL=https://heystack.example.com
   ```

5. Sign-in: Madstack asks for your account at that address. You can also put **Cloudflare Access** in front (Zero Trust, Access, Applications). If you do, add a second policy for the path `/webhooks/git` with the action **Bypass** (include **Everyone**): GitHub cannot sign in, and it proves who it is with a signature that Madstack checks.
   **For an AI agent (Claude Code) through `/mcp`:** Madstack protects `/mcp` with its own access tokens (create one in **Settings, Access, API tokens**, `/settings/access`), so if Cloudflare Access sits in front of the address, add another policy for the path `/mcp` with the action **Bypass** (include **Everyone**), the same way as for `/webhooks/git`. Without it Cloudflare answers the agent with a sign-in page and the connection fails. If you would rather not bypass, create a **Service Auth** token in Cloudflare (Zero Trust, Access, Service Auth), add a policy that allows it, and give the agent both headers next to the Madstack token: `claude mcp add --transport http madstack https://heystack.example.com/mcp --header "Authorization: Bearer hsk_..." --header "CF-Access-Client-Id: ..." --header "CF-Access-Client-Secret: ..."`. The public hostname must route `/mcp` to the API port (3001): with one hostname for Madstack that is the setting from step 3; with a separate hostname for the web app, use the API's. Madstack only offers `/mcp` when `MADSTACK_AUTH=on`. A tool that waits for a deployment (`get_run` with `wait_seconds`, `deploy_and_verify`) holds one request for up to 45 seconds, within Cloudflare's 100-second limit and Claude Code's tool timeout of about 60 seconds. **Next:** [agent-workflow.md](agent-workflow.md) says how an agent should use the connection (deploy a branch, check it, read the logs on failure), which token to give it and which tools to set to *ask*; each project's page has **Copy agent instructions** in its **⋯** menu, which makes the block to paste into the repository's `CLAUDE.md` or `AGENTS.md`.
6. In GitHub, open your repository, **Settings**, **Webhooks**, **Add webhook**: Payload URL `https://heystack.example.com/webhooks/git`, Content type `application/json`, the secret from Madstack's **Git Sync** page (under **Webhook secrets**, press **Reveal secret**; a repository has one secret, shared by all its sync configs), events **Pushes** and **Pull requests**.
7. Check: run `~/madstack/bin/madstack-doctor` (if the web app and the API have different public addresses, set `MADSTACK_API_URL=https://...` in the settings file to the API's address, so the doctor checks the one GitHub's webhooks use). Its **Remote access** part says whether Madstack answers at the public address, whether `cloudflared` is running, and whether GitHub's webhooks can get through (and exactly what to change if Cloudflare Access is in the way).

### Dev sites through the tunnel, and "last used" (optional)

Dev sites usually get their own public hostname on the same tunnel (`app-dev.example.com` → `http://localhost:5290`). To see on the Dashboard, the Deploy tab and Health, Machine's Memory tab when each one was last **used**, Madstack can sit in front of them with its small **usage proxy** (off until you turn it on; native installs only):

1. In Madstack, give each runbook its address: the project's **Deploy** tab, the Git Sync config, **Served URL** `https://app-dev.example.com`.
2. **Host** page, **Settings** tab, **Last used**: tick **Use the usage proxy** and **Save**. The section then says whether the proxy answers.
3. Start the proxy program once on the machine: `systemctl --user enable --now heystack-proxy.service` (installer) or, in a checkout run with pm2, `pm2 start deploy/pm2.live.config.cjs --only heystack-proxy && pm2 save`. The section should say **The proxy answers**.
4. In Cloudflare (**Zero Trust**, **Networks**, **Tunnels**, your tunnel, **Public hostnames**), edit **one** dev hostname and change its URL from `localhost:<app port>` to `localhost:3080`. Leave the hostname, DNS and Access as they are. Open the site: it looks the same. Do the others one at a time; the section's **Still bypasses the proxy** list says which are left.
5. To undo, change the URL back to the app's port. Madstack never edits cloudflared's configuration.

Visits from your home network to `http://<this machine>:<port>` are counted without the proxy (a look at the connections every 30 seconds). Madstack's own checks never count, and outside uptime monitors are ignored by default (the list is in the same section).

Madstack also catches a push whose webhook did not arrive (it compares with GitHub every few minutes and deploys after a short wait), so a tunnel that was down for a while only delays a deployment.

## Install the web app on a phone (Android)

Madstack's web app can be installed as a real app (Chrome on Android builds a *WebAPK*: its own icon, no browser bar, its own entry in the app list), not just a home-screen shortcut. It needs nothing on your side when you open Madstack on its own address (over `https`, or on `localhost`): open the menu in Chrome and choose **Install app**.

What makes it installable is in the web app: `manifest.webmanifest` (name, `id`, `start_url`, `scope`, `display: standalone`, colours, icons of 192 and 512 pixels and a maskable 512), the icons in `/icons/`, and a service worker (`/sw.js`) that is **network-only and caches nothing**: Madstack shows private data about your machine and projects, so no copy of any of it is ever kept on the phone. The page links the manifest with `crossorigin="use-credentials"`, so behind Cloudflare Access the browser fetches it with its sign-in cookie.

**Behind Cloudflare Access** Google's install service fetches the manifest and the icons itself, with no cookie, so Access must let exactly these paths through. In Cloudflare Zero Trust, Access, Applications, add a policy with the action **Bypass** (include **Everyone**) limited to these exact paths, on each hostname (for example `heystack.example.com` and `heystack-dev.example.com`):

```
/manifest.webmanifest
/icons/icon-192.png
/icons/icon-512.png
/icons/icon-maskable-512.png
```

`/sw.js` is not needed: the browser fetches the worker with its own cookie. Everything else stays behind the sign-in. Use the exact paths, not `/icons/*`. If the web app is served by `vite preview` or `vite` (as the live and dev copies are, under pm2), a file that does not exist answers `404`, not the app's page, so a typo in a path cannot look like a working one.

**Check it.** In Chrome (desktop is enough), open Madstack, press F12, **Application**, **Manifest**: there should be no errors or warnings, the identity shows `id` `/`, the three icons show their previews, and under *Installability* it says the page can be installed (the list is empty). **Application**, **Service workers** shows `/sw.js` as activated. Then check the bypass from any machine (no cookie): every line must say `200` with the type shown, and the last two must say `302` (Access still protects everything else) or `404` for a file that does not exist after the bypass is in:

```bash
for host in heystack.example.com heystack-dev.example.com; do
  for path in /manifest.webmanifest /icons/icon-192.png /icons/icon-512.png /icons/icon-maskable-512.png / /icons/missing.png; do
    printf '%-26s %-30s ' "$host" "$path"
    curl -s -o /dev/null --max-time 15 -w '%{http_code} %{content_type}\n' "https://$host$path"
  done
done
# expected, per host:
#   /manifest.webmanifest         200 application/manifest+json
#   /icons/icon-192.png           200 image/png        (the same for the other two icons)
#   /                             302 text/html        (the Access login: still protected)
#   /icons/missing.png            302 text/html        (not in the bypass: protected, as it should be)
```

Before the bypass exists every line says `302`. The app icons are in `packages/web/public/icons`.

## Update

Download the newer package, unpack it, and run **its** `install.sh`:

```bash
./install.sh
```

Madstack detects the existing installation and keeps your settings. It backs up the database first (`~/madstack/backups`), applies the new migrations, switches to the new version, restarts, and checks that the new version answers. **If it does not come up, the installer switches back to the previous version by itself** and tells you. The database is migrated forward in that case; migrations only add things, so the previous version keeps working.

## Go back, remove

- **An installation made when the product was called Heystack** (HEY-350) upgrades in place and keeps working: it stays in `~/heystack` with `config/heystack.env` and its `heystack` service, the old `HEYSTACK_*` settings are still read (the new `MADSTACK_*` name wins; `madstack-doctor` lists the old ones, rename them when convenient), the `heystack`, `heystack-doctor`, `heystack-backup`, ... commands stay as links to the new `madstack` ones, and pull requests still report as `heystack/ci` so branch protection that requires it keeps working. New installations use `~/madstack`, `config/madstack.env`, the service `madstack` and `madstack/ci`. Nothing is moved for you.
- Go back to the previous version by hand: `~/madstack/current/install.sh --rollback`
- Remove the program: `~/madstack/bin/madstack-uninstall`. It stops and removes the service and the program files. It keeps `~/madstack/config` (the encryption key!), `~/madstack/backups` and the database. Delete those yourself when you are sure.

## Backups and restoring

The installer sets up a **daily backup** (systemd timer, 02:30, kept 14 days) in `~/madstack/backups`, and also backs up before every update. Skip the timer with `--no-backup-timer` and schedule it yourself if you prefer.

- Back up now: `~/madstack/bin/madstack-backup`
- See the timer: `systemctl --user list-timers`
- Restore: `~/madstack/bin/madstack-restore ~/madstack/backups/<file>.dump`

`madstack-restore` checks the file, asks you to type `RESTORE`, stops Madstack, **saves a copy of your current data first** (`...-before-restore.dump`, so a restore can be undone by restoring that file), replaces the data, applies any newer migrations, checks that the stored tokens can still be read, starts Madstack and waits until it answers. If the restore fails part way, it puts the saved copy back by itself. A backup made by a *newer* Madstack than the one installed is refused (update first).

**Client tools and the server's version.** `pg_dump` refuses to back up a server newer than itself, and `pg_dump` and `pg_restore` from PostgreSQL **17 or newer** write a setting (`transaction_timeout`) that an older server rejects, so a restore with them would fail half way ("unrecognized configuration parameter"). That happens on a machine whose newest client tools are newer than its server, for example Ubuntu 26.04 (client 18) with a PostgreSQL 16 server. Madstack handles it before it touches anything: when `/usr/lib/postgresql/<server version>/bin` exists (Debian and Ubuntu keep each version's tools there, side by side), the installer, `madstack-backup` and `madstack-restore` always use those, whichever version is first on your `PATH`, and print which tools they chose. Otherwise they use the tools on `PATH` if those are the server's version, or newer but below 17. If none suits, they stop with a message that names the package to install (Debian/Ubuntu: `sudo apt install postgresql-client-16` for a 16 server; if apt does not find it, add the [PostgreSQL apt repository](https://www.postgresql.org/download/linux/ubuntu/) first). A restore that stops this way has not stopped Madstack, saved or dropped anything. `madstack-doctor` shows the same verdict under *Database*.

**The encryption key is not in the backups.** If you restore onto a machine with a different key, the restore finishes but the provider tokens cannot be read: the command exits with 3 and says so. Put the key you saved into `~/madstack/config/madstack.env` (`MADSTACK_ENCRYPTION_KEY=`), restart, and run `madstack-doctor` to confirm.

For an installation not made by `install.sh`, use `scripts/backup-db.sh` with `MADSTACK_ENV_FILE` and `MADSTACK_BACKUP_DIR`.

## Changing the encryption key

`~/madstack/bin/madstack-rotate-key` replaces `MADSTACK_ENCRYPTION_KEY` with a new random key and re-encrypts the stored provider tokens and secrets. Use it if the key was ever exposed (pasted in a chat, committed by mistake) or as routine housekeeping.

It stops Madstack briefly, takes a backup (`...-before-rotate.dump`), changes everything in one database transaction (if anything fails, nothing changes), writes the new key to `~/madstack/config/madstack.env`, starts Madstack and checks that every stored secret can be read. The new key is shown **once**: keep a copy.

The old key is kept in `~/madstack/config/previous-keys` (readable by you only), because **backups made before the rotation are encrypted with the old key**. When you restore such a backup, `madstack-restore` finds the old key there and re-encrypts the tokens with the current key by itself. You can also run `madstack-rotate-key --recover` after any restore that left tokens unreadable. Keep `previous-keys` with your copy of the key, and delete an old line only when you have deleted every backup that needs it.

## With Docker

Prefer containers? `docker compose` runs Madstack with its own PostgreSQL, a daily backup and sign-in on, with nothing else to install. The image is built from the same package for Raspberry Pi (arm64) and ordinary PCs (amd64):

```
mkdir madstack && cd madstack
curl -fsSLO https://github.com/widgemo/madstack-releases/releases/latest/download/compose.yml
printf 'POSTGRES_PASSWORD=%s\n' "$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')" > .env
docker compose up -d
docker compose logs madstack      # shows the one-time setup code for the first account
```

Docker is the quickest way to try Madstack, and it keeps the registry, uptime checks of addresses, notifications and integrations. A container cannot see the project folders and processes on your machine, so **deploying projects to the machine itself (Git Sync, Pipeline, port checks) needs the installer** above; `docker/README.md` has the table of what works where.

Then open http://localhost:3001. Settings (including the encryption key) and backups live in the `madstack-data` volume; doctor, backup, restore and key rotation work as described above, run through `docker compose exec` / `docker compose run --rm`. Update with `docker compose pull && docker compose up -d`. The full guide, including restore and key rotation commands, is [DOCKER.md](DOCKER.md).

## Something wrong?

Start with the doctor. It changes nothing; it checks the machine, the settings, the service, the database, the stored secrets and the backups, and says what to do about anything wrong:

```bash
~/madstack/bin/madstack-doctor          # a readable report
~/madstack/bin/madstack-doctor --json   # for scripts
```

To ask for help, run `~/madstack/bin/madstack-doctor --report` and paste the output into an issue (https://github.com/widgemo/madstack-releases/issues/new/choose) or an email to support@widgemo.com. The report says what is installed and what the checks found, and leaves out secrets, passwords, addresses and your home folder (read it before you post it).

The exit code is 0 when everything is fine, 1 with warnings and 2 when something needs fixing. For a Madstack that was not made by `install.sh`, point it at its settings file: `madstack-doctor --env-file /path/to/packages/api/.env --no-service`. What it checks:

- **System:** Node.js 20+, `pg_dump`, free disk space.
- **Settings:** the file is private (mode 600), the database address is set, the encryption key is strong, and sign-in is not off while Madstack listens on the network.
- **Service:** the systemd service runs and is enabled, it will start at boot (`linger`), and the running version is the installed one.
- **Database:** it connects, PostgreSQL 15+, and all migrations are applied.
- **Secrets:** every stored token and webhook secret can be decrypted with the current encryption key (a wrong or lost key shows up here).
- **Backups:** the newest backup is recent.

By hand:

- Is it running? `systemctl --user status madstack`
- Logs: `journalctl --user -u madstack -f`
- The settings: `~/madstack/config/madstack.env` (change a value, then `systemctl --user restart madstack`)
- Check the database tables: `~/madstack/bin/madstack-migrate --status`
- The command line tool: `~/madstack/bin/madstack --help` (if you chose another port: `~/madstack/bin/madstack config set-url http://127.0.0.1:<port>`)
