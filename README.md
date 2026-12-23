# Madstack

**Give your agents the whole stack, not just the code.**

Madstack runs on a machine you own, such as a Raspberry Pi, and turns your `dev` branch into a live site there: you push (or
your AI coding agent pushes), GitHub tells Madstack, and Madstack pulls the change, builds it, restarts the app, checks that
it works and tells you. Production can stay wherever it already lives (Vercel, GitHub Pages, Netlify...) or live on your own machine too. One screen shows what is
in git, what is deployed where, what has been released and what is up.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/dashboard-dark.png">
  <img alt="The Madstack Dashboard: what needs your attention by name, a few projects with their icons, and the latest deploys" src="images/dashboard-light.png">
</picture>

Madstack sends nothing to us: no telemetry, no account. Free and open source (AGPL-3.0; see [License](#license)), and Pro
features are free during the beta. The public source repository is coming with the public beta. It is in **beta** and works
with your own PostgreSQL database.

## Who it is for

- **Solo developers and self-hosters** with several projects, a Linux box at home or in a cupboard, and production somewhere
  else.
- **People who work with AI coding agents** and want the agent's branch to appear as a live site they can open, with the
  result reported back on the pull request.

**Not for you if** you want Madstack to host production, build container images or run Kubernetes; if you need user roles and
teams; or if you need software whose source is open (see [How it compares](#how-it-compares)).

## How it works

```mermaid
flowchart LR
  A["You or an AI agent<br/>merge into dev"] --> G["GitHub"]
  G -- "webhook" --> H["Madstack<br/>on your box"]
  H -- "pull, build, restart,<br/>check the page" --> S["the dev site<br/>on your box"]
  H -- "comment and status<br/>on the pull request" --> G
  H -. "message to your phone<br/>or to the agent" .-> P["ntfy or a<br/>signed webhook"]
  G -- "merge into main" --> V["Vercel, Pages...<br/>production"]
```

- A push to a watched branch starts a **runbook**: install, build, migrate, restart, check the page for the right status and
  text. A newer push replaces one that is still waiting; a missed webhook is noticed and deployed anyway.
- If a deploy goes wrong you can **force-resync** the checkout to GitHub or **roll back** to an earlier deployment.
- The pull request gets **one comment that updates itself**: deploying, deployed or failed, the address, the checks.
- A **Cloudflare Tunnel** makes the box reachable from anywhere without opening a port; `madstack-doctor` checks that GitHub's
  webhooks can get through ([guide](INSTALL.md)).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/status-dark.png">
  <img alt="Health, Status: what needs attention, the incidents of the last 7 days and the uptime of every project" src="images/status-light.png">
</picture>

## What you get

- **A registry of your projects**: ports, repositories, hosting, notes and stack in one place.
- **Uptime and incidents**: ports and addresses are checked every few minutes; the Status page shows the last 24 hours and 7
  days and what went down when.
- **Pipeline and releases**: branch state, uncommitted and unreleased work, dev against main, whether GitHub protects the
  branch, and a timeline of what shipped (tags, merges to main, Vercel production deploys).
- **Git Sync deployments** with a visible history, logs, a queue that runs one deployment at a time per checkout, and
  verification steps.
- **Backups you can see**: tell Madstack how often a backup, database dump or cron task should succeed and it shows, per
  project, whether it did, how big it was and how old it is, whatever tool makes it ([JOBS.md](JOBS.md)). It only watches;
  it never runs or restores anything.
- **The machine itself**: disk, memory, CPU temperature, Raspberry Pi power trouble, a restart that is needed, and drives that must
  be mounted (such as a NAS share for backups), on the Machine page (under Health), with a message when a disk fills or a drive is gone.
  Everything is switchable, and it only reads.
- **Messages** to ntfy (your phone) or a signed webhook when a deploy fails, a project goes down, a backup is overdue or the
  machine has a problem.
- **For agents and scripts**: access tokens limited to *read* or *read and deploy*, an OpenAPI description of the API, and
  `madstack deploy` / `madstack runs` with `--json` ([AGENTS.md](AGENTS.md)).
- **Optional AI questions** about your projects, answered by Claude with your own API key (off by default).
- **Looks after itself**: `madstack-doctor`, daily backups, restore, and encryption key rotation.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/activity-dark.png">
  <img alt="Deploys, Activity: what failed, each repository Madstack deploys, and the recent deploys" src="images/activity-light.png">
</picture>

## How it compares

| | What it is | How Madstack differs |
|---|---|---|
| **Coolify, Dokploy, Dokku, CapRover** | Container platforms that become your host | Madstack assumes you already have a host and runs your apps as ordinary processes (PM2, systemd), with no containers and no proxy to replace. It adds the picture across providers: git, releases, deploys and uptime together. *They are ahead on per-pull-request preview environments, which Madstack does not have yet.* |
| **Komodo** | Build and deploy automation for Docker and Compose across servers | Madstack is not a container tool and works with one machine. |
| **webhookr, Git Web Manager** | Small "webhook, pull, run a command" tools | That loop is the part everyone has; Madstack adds the project registry, releases, branch protection, hosting state, access control and a history of runs. |
| **GitHub Actions runners, Woodpecker, Jenkins** | Pipelines you write as YAML | They can approximate the loop. Madstack is complementary: keep your tests there, and use Madstack to serve the result and to see everything in one place. |

Madstack is open source too (AGPL-3.0), like most of the tools above. What you get: free use in production for yourself
and your organization (including business use), no telemetry and no account, checksums for every download, the licences of
the third-party software it contains, and one person who answers for it.

## Install

You need a Linux machine (a Raspberry Pi 4 or 5 is fine) and either Docker or Node.js 20+ with PostgreSQL 15+. Docker is the
quickest way to try it, but a container cannot deploy to the machine itself; for that, use the installer
([what works where](DOCKER.md)).

**With the installer** (Linux with systemd): download the package from the
[releases](https://github.com/widgemo/madstack-releases/releases), check it and run `./install.sh`. It uses a PostgreSQL
server you already have, or offers to install one (Debian, Ubuntu, Raspberry Pi OS; it asks first). See
[INSTALL.md](INSTALL.md).

**With Docker** (PostgreSQL included, arm64 and amd64):

```
mkdir madstack && cd madstack
curl -fsSLO https://github.com/widgemo/madstack-releases/releases/latest/download/compose.yml
printf 'POSTGRES_PASSWORD=%s\n' "$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')" > .env
docker compose up -d
docker compose logs madstack     # shows the one-time setup code for your first account
```

Open http://localhost:3001 and create the first account with that code.

Updating is the same command again with the newer package (the installer backs up first and switches back by itself if the
new version does not start), or `docker compose pull && docker compose up -d`.

## Documentation

- [SETUP.md](SETUP.md): from install to a served dev branch: signing in, adding a project, two clones, the tunnel, tokens and Claude Code
- [INSTALL.md](INSTALL.md): requirements, install, update, reaching it from anywhere, backups and restore, key rotation
- [DOCKER.md](DOCKER.md): running with Docker Compose, and what works in a container
- [AGENTS.md](AGENTS.md): using Madstack from an AI agent or a script (tokens, the API, the command line)
- [JOBS.md](JOBS.md): watching your backups, database dumps and scheduled jobs (restic, borg, rsync, cron, any tool)
- [LIMITATIONS.md](LIMITATIONS.md): what Madstack does not do (yet)
- [FAQ.md](FAQ.md)
- [BETA.md](BETA.md): what to try and how to tell us what is wrong
- [SUPPORT.md](SUPPORT.md): getting help (it is free)
- [PRIVACY.md](PRIVACY.md): what leaves your machine
- [SECURITY.md](SECURITY.md): reporting a vulnerability

## License

Madstack is free and open source under the **GNU Affero General Public License v3** (AGPL-3.0-only): read it in
[LICENSE](LICENSE). You may use, change and share it, including for your own business; if you run a modified version for
other people over a network, you must offer them its source. The name "Madstack" and the Widgemo name are trademarks of
Widgemo LLC ([NOTICE](NOTICE)). Pro features are free during the beta. The licences of the third-party software it contains
are in `THIRD-PARTY-NOTICES.txt` inside every download. Nothing has to be accepted to install or run it.

## Support and feedback

Found a problem or have an idea? Open an [issue](https://github.com/widgemo/madstack-releases/issues/new/choose)
(run `madstack-doctor --report` first and paste the output), or email support@widgemo.com. See [SUPPORT.md](SUPPORT.md).
