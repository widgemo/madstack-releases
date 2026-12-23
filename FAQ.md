# FAQ

**Is Madstack free?**
Yes. Madstack is free and open source (AGPL-3.0), and Pro features are free during the beta. You can install it and use it
in production, including for your own business. Nothing has to be accepted to install or run it. See [LICENSE](LICENSE).

**Is it open source?**
Yes. Madstack is free software under the GNU Affero General Public License, version 3 (AGPL-3.0). You can read, change and
share the code; if you run a modified version for other people over a network, you must offer them its source. The name
"Madstack" and the Widgemo name are trademarks of Widgemo LLC (see [NOTICE](NOTICE)). The public source repository is
coming with the public beta; until then the app's About box and this repository's downloads are what is published. Paid
add-ons for teams and hosting may come later as separate, closed products; the free features stay free.

**How is this different from Coolify, Dokploy and similar tools?**
They are container platforms that host your apps. Madstack works with the host you already have (Vercel, GitHub Pages, ...) and
adds a machine of your own, from the first prompt to the live URL, with no containers. The comparison is in
[README.md](README.md#how-it-compares); what Madstack does not do is in [LIMITATIONS.md](LIMITATIONS.md).

**What do I need to run it?**
A Linux machine and either Docker (PostgreSQL is included), or Node.js 20 or newer plus a PostgreSQL 15 or newer
server (the installer uses one you already have; on Debian, Ubuntu and Raspberry Pi OS it can offer to install one for you, and only does so if you say yes). It runs on arm64 (Raspberry Pi)
and amd64. macOS can run the package by hand (see README.txt inside the package); the installer is for Linux with
systemd.

**Where does my data go?**
Nowhere. Everything is stored in your own database on your own machine. There is no telemetry, no account with us
and no update check. Madstack only connects to services you set up (hosting providers, GitHub, your own status
check addresses, and the AI provider you choose if you turn on AI queries). Details: [PRIVACY.md](PRIVACY.md).

**Are the AI queries required?**
No. They are off until you choose an AI provider in Settings, Integrations, AI (Anthropic, OpenAI, Ollama, or an
OpenAI-compatible endpoint such as a gateway in front of a model on your own network), or set an Anthropic API key. When you ask a
question, information about your projects is sent to that provider to answer it: a cloud provider receives it over the
internet; a model on your own network receives it without anything leaving your network.

**How do I back up and restore?**
The installer and the Docker setup make a daily backup. `madstack-backup` makes one now, `madstack-restore` restores
one (it saves a copy of your current data first). **Keep a copy of your encryption key**: it is not inside backups,
and without it stored provider tokens cannot be read after a restore. See [INSTALL.md](INSTALL.md).

**I lost my encryption key.**
Everything else is intact, but the provider tokens and webhook secrets Madstack stored cannot be decrypted. Enter
those integrations and webhooks again in Madstack. If you changed the key with `madstack-rotate-key`, the older keys
are kept in `config/previous-keys` and restores use them.

**Can I put it on the internet?**
By default it listens on this machine only. To reach it from other computers set `API_HOST=0.0.0.0` (or
`MADSTACK_BIND=0.0.0.0` with Docker), keep sign-in on, set `MADSTACK_ALLOWED_ORIGINS` to the address you use, and put
a TLS-terminating proxy in front. Madstack can run commands on the machine it is installed on (deployment runbooks):
treat access to it like shell access.

**How do I update?**
Run the installer from the newer package, or `docker compose pull && docker compose up -d`. It takes a backup first
and rolls back by itself if the new version does not start. `./install.sh --rollback` goes back by hand.

**How do I uninstall?**
`~/madstack/bin/madstack-uninstall` removes the program and the service and keeps your settings, backups and database.
For Docker: `docker compose down` (add `-v` to also delete the data).

**Something is wrong.**
Run `~/madstack/bin/madstack-doctor` (or `docker compose exec madstack madstack-doctor`). It checks the machine, the
settings, the service, the database, the stored secrets and the backups and says what to do about each problem.

**How do I get help or report a problem?**
Open an [issue](https://github.com/widgemo/madstack-releases/issues/new/choose) and paste the output of `madstack-doctor --report` (it leaves out secrets, addresses and your home folder), or email support@widgemo.com. Security problems: see [SECURITY.md](SECURITY.md).
