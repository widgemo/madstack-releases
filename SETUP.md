# Setting up a project in Madstack

This guide is for solo developers and self-hosters who have installed Madstack and want to add their own apps: from a
catalog entry with nothing else, up to "push to GitHub, Madstack deploys it to my box and tells me whether it came up".

Everything here describes what Madstack does today. Names in `<angle brackets>` are placeholders for your own values:
`<app>` is your app's name, `<pi-ip>` your machine's address on your network, `heystack-api.example.com` the public
address of your Madstack API.

Contents

1. [Install and first run](#1-install-and-first-run)
2. [Signing in: built-in or Cloudflare Access](#2-signing-in-built-in-or-cloudflare-access)
3. [Concepts](#3-concepts)
4. [Minimum setup: a catalog entry with no local copy](#4-minimum-setup-a-catalog-entry-with-no-local-copy)
5. [Common scenarios](#5-common-scenarios)
6. [The recommended way of working: two clones](#6-the-recommended-way-of-working-two-clones)
7. [Remote access: Cloudflare Tunnel and DNS](#7-remote-access-cloudflare-tunnel-and-dns)
8. [Tokens, the API and Claude Code](#8-tokens-the-api-and-claude-code)
9. [Troubleshooting](#9-troubleshooting)

**The shortest path** from nothing to a served dev branch: install (section 1), add a project with a Git Sync config
(section 5, scenario a), build the three-step runbook ([the recipe](#the-runbook-recipe)), add the GitHub webhook
([Webhook setup](#webhook-setup-on-github)), push to `dev`. Section 7 is only needed so that GitHub can reach your
machine; until then, **Pull Now** on the Git Sync card deploys by hand.

---

## 1. Install and first run

You need a Linux machine with systemd (Raspberry Pi OS, Ubuntu, Debian), a normal user account, Node.js 20 or newer,
PostgreSQL 15 or newer (the installer offers to install it on Debian, Ubuntu and Raspberry Pi OS) and `curl`. No GitHub
account or token is needed to install. The full details, including macOS notes, updating, backups and going back, are in
[INSTALL.md](INSTALL.md).

```bash
VERSION=0.33.0    # the newest version is at the top of the releases page
curl -fsSLO https://github.com/widgemo/madstack-releases/releases/download/v$VERSION/madstack-$VERSION.tar.gz
curl -fsSLO https://github.com/widgemo/madstack-releases/releases/download/v$VERSION/SHA256SUMS
sha256sum -c SHA256SUMS
tar -xzf madstack-$VERSION.tar.gz
cd madstack-$VERSION
./install.sh
```

The installer checks the machine, asks for the port (3001) and whether other computers may
connect, and asks for the database address (or offers to set PostgreSQL up). It then installs a systemd user service called
`heystack`, starts it and checks that it answers. At the end it prints three things:

- the **address** to open (for example `http://127.0.0.1:3001`),
- a **one-time setup code**,
- the **encryption key**, once. Keep a copy somewhere safe: it protects the provider tokens Madstack stores and is not in
  database backups.

First run:

1. Open the address. Madstack shows the create-account form. Enter a user name, a password and the setup code.
2. Sign in. Sign-in is on from the start.
3. To start Madstack at boot even when nobody is logged in, run `sudo loginctl enable-linger $USER` once (the installer
   prints this when it is needed).
4. Check the machine: `~/madstack/bin/madstack-doctor`. It changes nothing and says what to fix.

Prefer Docker? `docker compose up -d` runs Madstack with its own PostgreSQL ([INSTALL.md](INSTALL.md),
*With Docker*). It is the quickest way to try Madstack, but a container cannot see your project folders and processes, so
**deploying projects to the machine (Git Sync) needs the installer**.

Then click **+ Add Project** and continue with section 4 or 5.

---

## 2. Signing in: built-in or Cloudflare Access

Madstack can run commands on the machine it is installed on (runbook steps, Git Sync), so anything that can reach it must
sign in. There are two ways, and you can use both.

**Built-in sign-in** (the default of the installer, `MADSTACK_AUTH=on` in `~/madstack/config/madstack.env`). You create the
account with the one-time setup code on first run. **Settings, Access, Sign-in** changes the password; **Settings, Access,
API tokens** makes tokens for scripts and agents (section 8). Anyone who reaches the address, for example from your home
network, gets the Madstack sign-in page. Use this when Madstack is only on your own network, or when you do not want a
third party in the way.

**Cloudflare Access** (Zero Trust). When the public address is protected by Cloudflare Access, Madstack can accept that
login instead of asking again. In `~/madstack/config/madstack.env` set `CF_ACCESS_TEAM_DOMAIN` (for example
`yourteam.cloudflareaccess.com`) and `CF_ACCESS_AUD` (the application's *Audience (AUD) tag*: Zero Trust, Access,
Applications, your application, Overview), and optionally `MADSTACK_ALLOWED_EMAILS`, then restart:

```bash
systemctl --user restart madstack
```

Madstack verifies Cloudflare's signed token, so it cannot be forged. Whatever sits in front, two paths must stay reachable
without a Cloudflare sign-in, because their callers cannot sign in: `/webhooks/git` (GitHub proves itself with a
signature) and `/mcp` (an AI agent proves itself with a Madstack token). Section 7 shows the **Bypass** policy.

---

## 3. Concepts

### Project

A project is one entry in Madstack: a name, a status, a type, ports, stack tags, notes, repositories and hosting
services. You create it with **Add Project** and change it with **Edit Project**. A project can be only a catalog entry.
Nothing needs to run on your machine for it to exist.

The form is in groups: **Basics** (name, status, type, description, image), **Source and releases** (Local repo path,
What counts as released?) and **Notes** on the left, and **Stack Tags**, **Ports**, **Repositories** and **Hosting
Services** on the right. On a narrow screen the groups are one under the other, in that order.

### Repositories

The **Repositories** list in Edit Project holds the GitHub (or GitLab, Bitbucket, other) addresses of the project. An entry
has an address, a type, an optional label and an optional description. The same address can be listed more than once, each
entry with its own label (for example "Dev (follows dev)" and "Live (follows main)"). That is how two Git Sync configs
can watch one GitHub repository.

A repository entry on its own does nothing on your machine. It becomes active when a **Git Sync config** points at it.

### Git Sync config

A Git Sync config tells Madstack: "when this branch of this repository changes on GitHub, update this folder on this
machine and run these steps". You add it on the project's **Deploy** tab, under **Git Sync** (**Configure Git Sync**).

| Field | What it means |
|---|---|
| Repository | One of the project's repository entries. **There is at most one config per repository entry.** |
| Provider | GitHub. Bitbucket and GitLab are listed in the form as "coming soon". |
| Local path | An existing folder on the machine that is a git clone. Saved only if it exists and is a git work tree. |
| Watch branch | The branch to follow. Defaults to `dev`. Saved only if it exists locally or on `origin`. |
| Served address (optional) | Where this deploy can be seen. Shown on the GitHub deployment and in the pull request comment. |
| Restart processes (optional) | Restart targets: pm2, systemd or docker names. See [below](#restart-targets-and-the-runbook). |
| Enable sync | Off by default. A config that is not enabled ignores webhooks. |
| Catch missed webhooks | On by default. See [below](#catch-missed-webhooks). |

A config also keeps a default failure policy and a log level (set in the runbook panel), the detected package manager and
framework, and the result of its last run.

### Two different "local" paths

A project can have two folders, and they do different jobs:

- **Local repo path** (Edit Project). Optional. It must be a git repository on this machine. It feeds the Pipeline and
  Git state views.
- **Local path** (Git Sync config). The folder Madstack runs `git pull` and the runbook in.

When Madstack looks at a project's git state (branch, uncommitted changes, unreleased commits, release history, the **Git
state** card), **the Git Sync config's local path wins**, and the project's Local repo path is the fallback. So
you do not have to fill in both. One is enough, and if both are set, the Git Sync one is used.

A project counts as having **no local copy** only when it has neither a Local repo path nor any Git Sync config.

### Restart targets and the runbook

There are two ways to say how your app is reloaded after an update:

- **Restart processes** on the Git Sync config (pm2, systemd or docker). With **no runbook steps**, a deploy is: `git pull`,
  then restart these targets.
- A **runbook**: an ordered list of steps on the Deploy tab. **Once a runbook has steps, it replaces the automatic
  restart.** Madstack no longer restarts the targets by itself. Add a **restart** step, or your app will not reload. The
  runbook panel warns you when the config has restart targets but the runbook has no restart step.

A restart step with no process name of its own uses the config's first restart target, so you can name the process once.

Every deploy starts with the same first part that is not a step: `git pull` (or `git fetch --tags origin` when the
checkout is pinned to a tag or commit and so has no branch). If it fails, the run fails and no step runs.

### Step types

Steps run in order, in the Local path folder, through the shell. Each has an optional label and an **On failure** setting
(**inherit**, **stop** or **continue**). *Inherit* uses the config's default failure policy, which is **stop**. A step that
times out after 5 minutes counts as failed, and it is **stopped**, together with everything it started: Madstack sends
`SIGTERM` to the step's process group, then `SIGKILL` to whatever is still running 10 seconds later, and the run log says
"Step killed after its timeout of 5 minutes". The signal and the delay are settings (`MADSTACK_STEP_KILL_SIGNAL`,
`MADSTACK_STEP_KILL_GRACE_SECONDS` in the API's `.env`). A program that a step starts in a session of its own (`setsid`,
a daemon such as pm2's) is not stopped, which is what a step that starts a server needs. Steps after a failed **stop** step
are shown as skipped.

| Step | What it runs |
|---|---|
| **install** | Detects the package manager from the lockfile and runs: pnpm → `pnpm install`; npm → `npm ci`; yarn → `yarn install --frozen-lockfile`; pip → `pip install -r requirements.txt`; bundle → `bundle install`; cargo → `cargo fetch`. Detection looks for `pnpm-lock.yaml`, then `package-lock.json`, `yarn.lock`, `requirements.txt` or `Pipfile.lock`, `Gemfile.lock`, `Cargo.lock`, in that order. With none of them the step fails with "package manager not detected". |
| **build** | pnpm → `pnpm build`; npm → `npm run build`; yarn → `yarn build`; cargo → `cargo build --release`. |
| **migrate** | Picks a command from the detected framework: Prisma (the package's `db:migrate` script, or `npx prisma migrate deploy`), Django, Alembic, Rails, Flyway; without a framework, the `db:migrate` script if there is one. |
| **seed** | Prisma (`db:seed`), Django (`loaddata`) or Rails (`db:seed`). Fails for other frameworks. |
| **restart** | Restarts one pm2, systemd or docker process by name. |
| **health_check** | Sends an HTTP GET and checks the answer. See [below](#health-checks). |
| **script** | Any shell command you write. "Advanced: use only when no curated step fits." |

The package manager and framework are detected the first time a runbook runs and then remembered. The step list in the
Deploy tab shows the exact command each step will run.

The steps do not inherit Madstack's own settings: the variables that belong to Madstack itself (`DATABASE_URL`, `NODE_ENV`,
its port and similar) are removed from the environment they run in, so your app's install and build behave as they would in
your own terminal.

### Health checks

A **health_check** step requests a URL and passes only if the answer fits. Fields:

- **URL**: for example `http://localhost:<port>/`.
- **Timeout (ms)**: per attempt. Default 5000.
- **Retries**: attempts, between 1 and 10. Default 3. Between attempts Madstack waits 2 s, then 4 s, 6 s, up to 10 s, so
  an app that is still starting has time to come up.
- **Expected HTTP status**: an exact status. Empty means any 2xx.
- **The page must contain** (optional, case-sensitive, up to 200 characters): text that must appear in the first
  megabyte of the response. It catches a page that answers 200 but shows an error or a maintenance screen.

A failed health check fails the run (unless the step is set to **continue**). The result is also listed in the pull
request comment if you have that switched on.

### Webhook secrets

GitHub allows one webhook, with one secret, per repository. So **the secret belongs to the repository, not to a Git Sync
config**: every config that watches the same repository shares it. Madstack creates the secret for the first config and
reuses it for the next ones.

On the **Git Sync** page, under **Webhook secrets**, each repository shows its configs and whether GitHub's last delivery
verified or was refused. There you can **Reveal secret** (to paste it into GitHub) and **Rotate secret…**. After a rotation
the old secret keeps working for 24 hours so you have time to update GitHub. Revealing and rotating are recorded in the
project's history.

### Catch missed webhooks

GitHub does not retry a webhook, and a tunnel can be down. Every monitor round (5 minutes by default), Madstack asks GitHub
for the head of the watched branch of every enabled config that has **Catch missed webhooks** on. When GitHub is ahead of the
checkout for longer than the **grace period** (10 minutes by default), Madstack starts the deploy itself, shown as a
polling run. The same commit is not retried within the **retry period** (1 hour by default). Both are set in **Settings,
General, Git Sync polling**.

It is only used for a checkout that follows its watched branch. A checkout on another branch, or pinned to a tag or commit,
is skipped. After a rollback, polling waits until GitHub has a newer commit.

### PR checks (optional)

Separate from the runbook: a **check runbook** runs a pull request's checks (install, typecheck, tests, build) on this machine,
in a throwaway folder, when the pull request is opened or updated. It never touches the served checkout and never restarts
anything. Off until switched on in **Settings, Deploys & Git, Pull request checks**.

1. Switch on **Run pull request checks** in Settings, Deploys & Git, Pull request checks, and confirm (the limits under Advanced can stay as they are).
2. Open the project, **Deploy** tab, section **PR checks**, and press **Set up PR checks**.
3. Press **Suggest steps**: it reads `package.json` (install, then lint, typecheck, tests, build). Change what you like, then
   **Save steps**.
4. Make sure GitHub's webhook for the repository sends **Pull requests** (the Git Sync setup above already ticks it). For a
   repository without Git Sync, copy its new webhook secret from the **Git Sync** page into GitHub.
5. Open a pull request. Its check shows under **Recent runs**; **Log** shows each step's output. **Run checks** with a pull
   request number or a branch runs them without pushing.
6. To see the result on the pull request itself: in **Settings, Integrations, GitHub**, the integration must be on and the
   repository owner's token needs **Commit statuses: Read and write** (on github.com: your picture, **Settings**,
   **Developer settings**, **Personal access tokens**, **Fine-grained tokens**, the token, **Edit**, **Repository
   permissions**, **Commit statuses**, **Read and write**, **Update**). The pull request then shows **madstack/ci**: pending,
   then passed or failed, with **Details** opening the run's page in Madstack.
7. To block merging until it passes: on github.com, the repository's **Settings**, **Branches** (or **Rules**, **Rulesets**),
   the rule for `dev`, tick **Require status checks to pass before merging**, search for **madstack/ci**, add it, and
   **Save changes**. It is listed once one check has reported.

Pull requests from forks are skipped (with a note) unless *Run pull requests from forks* is on for that check runbook; the steps
run as Madstack's own user, so leave it off for repositories where strangers can open pull requests.

### What counts as released

Edit Project has **What counts as released?**. It drives Deploys, Releases and what the Pipeline calls "unreleased":

- **Merged to main**: a commit on `main`'s first-parent history (for example a merged pull request).
- **A release tag**: a git tag.
- **Production deploy (Vercel, GitHub Pages)**: a ready production deployment. The project must be linked to a
  Vercel or GitHub Pages project on the Deploy tab (Settings, Integrations first).

Merged to main and release tag read the local copy; for a project with no local copy they read GitHub instead, which needs
a GitHub repository linked to the project and a GitHub token saved in Settings.

### Hosting services

The **Hosting Services** list in Edit Project is a catalog of where the project lives: Vercel, Netlify, Cloudflare, ngrok,
Render, Railway, Fly.io, GitHub Pages or Other, each with an address, a label, an optional description and one or more roles
(Hosting, DNS, Tunnel/proxy, Access/auth, CDN, Other). It documents things; it does not deploy anything. Deploy status for
Vercel and GitHub Pages comes from an integration (Settings, Integrations), linked to the project on its Deploy tab.

---

## 4. Minimum setup: a catalog entry with no local copy

1. Click **+ Add Project**.
2. Fill in **Name**. Everything else is optional.
3. Add the GitHub address under **Repositories**, and the live site under **Hosting Services**, if you want them on the
   project page.
4. Leave **Local repo path** empty and do not configure Git Sync.

You get a project with ports, notes, repositories, hosting entries and status checks. It is shown with a **No local copy**
badge. For such a project:

- Git Sync, branch management and local release notes are unavailable.
- Release history can still be read from GitHub (with a linked GitHub repository and a token in Settings).
- Pi-wide backups that cover every project are not shown on its card.

To turn the local features on later, either set a Local repo path or add a Git Sync config.

---

## 5. Common scenarios

In all of them, the first step is the same: on the project's page open **Edit Project** and add the repository entry
(**Repositories**) before you configure Git Sync. Then open the **Deploy** tab.

### a) One clone serving dev

You have one clone on the machine, it follows `dev`, and the app runs from it.

| Where | Field | Value |
|---|---|---|
| Edit Project | Local repo path | empty (the Git Sync path is used), or the same folder |
| Edit Project | Repositories | `https://github.com/<owner>/<app>` |
| Edit Project | Ports | the port the app listens on |
| Git Sync | Local path | `~/projects/<app>` (type the full path) |
| Git Sync | Watch branch | `dev` |
| Git Sync | Restart processes | pm2, `<app>` (or use a restart step) |
| Git Sync | Enable sync | on |
| Runbook | steps | install, restart, health_check (see [the recipe](#the-runbook-recipe)) |

This works, with one catch: **anything that switches branches in that folder changes what dev serves.** If you edit in
the same clone, use scenario (c) with a working clone, described in section 6.

### b) Dev and live on the same machine (how Madstack runs itself)

Two clones of the same repository on one machine, each followed by its own config.

1. In Edit Project add the repository **twice**, with labels such as "Dev (follows dev)" and "Live (follows main)".
2. Add one Git Sync config for each entry:

| | Dev config | Live config |
|---|---|---|
| Repository | the "Dev" entry | the "Live" entry |
| Local path | `~/projects/<app>-dev` | `~/projects/<app>-live` |
| Watch branch | `dev` | `main` |
| Restart processes | pm2 `<app>-dev` | pm2 `<app>-live` |
| Served address | `http://<pi-ip>:<dev-port>` | your public address |

Both configs share the one webhook secret. A push to `dev` runs only the dev config, and a push to `main` only the live
config. Give each a runbook that fits it; the live one may add a migrate step.

Never run migrations for one checkout against the other's database. Each clone needs its own `.env`.

### c) Dev served locally, main on Vercel or GitHub Pages

Dev is served from your machine; production is deployed by the host when `main` changes, so Madstack does **not** deploy
`main`.

| Where | Field | Value |
|---|---|---|
| Edit Project | Repositories | the GitHub address |
| Edit Project | Hosting Services | Vercel (or GitHub Pages), the production URL, role Hosting |
| Edit Project | What counts as released? | Production deploy (Vercel, GitHub Pages), or Merged to main |
| Git Sync | Local path | `~/projects/<app>-dev` |
| Git Sync | Watch branch | `dev` |
| Git Sync | Restart processes | pm2 `<app>-dev` |
| Runbook | steps | install, (build,) restart, health_check |
| Settings, Integrations | Vercel / GitHub Pages | add it, then **Auto-link projects**, or link on the Deploy tab |

There is no Git Sync config for `main`. Vercel or GitHub Pages deploys it, and the linked integration shows its deploy
status.

### d) Static site

A static site has nothing to restart.

- Served by something that reads files: a **build** step only. A web server that serves the build folder (nginx, Caddy)
  needs no restart.
- Served by a process (for example `vite preview`): install, build, restart, health_check.

Fields as in scenario (a) or (c). Leave **Restart processes** empty if nothing needs restarting. With no restart targets,
Madstack does not warn about a missing restart step. The health check URL is the served address.

### e) An AI agent works on a feature branch, you merge to dev, a webhook runs the runbook

This is scenario (c) with an agent in the loop. It is the way Madstack was built for.

1. Set up scenario (c): a served clone on `dev`, a runbook of install, restart and health_check, and the GitHub webhook.
2. Give the agent its own clone (the working clone, section 6) and a token (section 8), and paste the project's **Copy agent
   instructions** block (the project page, **⋯** menu) into the repository's `CLAUDE.md` or `AGENTS.md`.
3. The agent works on `feature/<something>`, runs the tests, pushes and opens a pull request into `dev`. If you set up
   [PR checks](#pr-checks-optional), they run on your machine and report on the pull request as `madstack/ci`.
4. You (or the agent, if you allow it) merge the pull request. GitHub sends the webhook, and Madstack runs the runbook in the
   served clone.
5. The agent calls `deploy_and_verify` with the project and `dev`, which waits for the run and answers with the served
   address, the commit and, if something failed, which step and what it printed. It looks at the page and reports back.
6. You merge `dev` into `main` by hand. Vercel or GitHub Pages deploys it, and the project's **released** setting (below)
   decides when Madstack calls it released.

**Releases.** In **Edit Project**, **What counts as released?** is one of: **Merged to main** (a commit on `main`'s
first-parent history), **A release tag** (a git tag) or **Production deploy (Vercel, GitHub Pages)** (a ready production
deployment; link the project on the Deploy tab first). It drives the Releases page and what the Pipeline calls
"unreleased". Pick *Production deploy* when `main` is deployed by a host, *Merged to main* when merging is the release, and
*A release tag* when you tag versions.

---

## 6. The recommended way of working: two clones

**Use two clones of the same repository on the machine: one that Madstack serves, and one that you (or your AI agent)
edit.**

| Folder | Role | Who touches it |
|---|---|---|
| `~/projects/<app>-dev` | **Served clone** | Only Madstack. It stays on `dev`, pulls and serves it. This is the Git Sync config's Local path. |
| `~/projects/<app>` | **Working clone** | You, or an AI agent. Feature branches, edits, tests. Optionally served on its own preview port. |

```
  GitHub  (the one repository)
     ^  push feature branch,           |  webhook: "dev changed"
     |  open pull request into dev     v
 ┌───────────────────┐          ┌─────────────────────────────┐
 │ WORKING clone     │          │ SERVED clone                │
 │ ~/projects/<app>  │          │ ~/projects/<app>-dev        │
 │ you or the agent  │          │ only Madstack touches it    │
 │ any branch, edits │          │ always on dev:              │
 │ tests, commits    │          │ git pull, install, restart, │
 └───────────────────┘          │ health check  -> port 5290  │
                                └─────────────────────────────┘
```

**Why two, and not one:** Madstack deploys by running `git pull` in the config's Local path. If that is the folder where you
(or an agent) check out a feature branch, three things go wrong at once: what dev serves silently changes to your
half-finished branch; a deploy on top of uncommitted work can fail; and Madstack's polling skips a checkout that is not on
the watched branch, so a missed webhook goes unnoticed. With a clone only Madstack touches, none of these can happen. And
the working clone is free: you can break it, switch branches, run tests and let an agent loose in it without taking the dev
site down.

**Production** is a third place, not a third clone you need: Vercel or GitHub Pages deploys `main` by itself. If production
also runs on this machine, add a live clone (`~/projects/<app>-live`, followed by a config for `main`, scenario b).

Clone the same GitHub repository twice:

```bash
mkdir -p ~/projects && cd ~/projects
git clone git@github.com:<owner>/<app>.git               # working clone
git clone git@github.com:<owner>/<app>.git <app>-dev      # SERVED clone
cd <app>-dev && git checkout dev
```

Each clone gets its own `.env` (copy it, do not share it), and any other file that your app needs and git does not hold.

### Naming and a port plan

- Folders: `<app>`, `<app>-dev` (and `<app>-live` if live runs here too).
- pm2 names: `<app>-dev` for the dev server and `<app>-preview` for the optional preview of the working clone (and
  `<app>-live` if live runs here too).
- Ports: pick one block per app and keep the same offsets. For example, with the base 5290:

| Port | Used by |
|---|---|
| 5290 | `<app>-dev` (served clone), recorded as the project's port |
| 5291 | `<app>-preview` (working clone, optional) |
| 5292 | `<app>-live` (only if live also runs on this machine) |

Add each port to the project (**Ports** in Edit Project) so the Status page checks it.

### The flow

```
feature branch (working clone)
   └─ pull request into dev ── merged on GitHub
         └─ GitHub webhook ─► Madstack (served clone)
               git pull → install → restart → health_check
   └─ pull request dev into main ── merged by you
         └─ Vercel / GitHub Pages deploys, or the live config runs
               └─ release (tag or merge, as the project's "released" setting says)
```

1. Work on a feature branch in the working clone. Push it and open a pull request into `dev`.
2. Merge the pull request. GitHub sends a webhook. Madstack checks the signature and queues a deploy for each enabled
   config whose watched branch was pushed. A merged pull request also sends a pull-request event, so you may see two
   deliveries; deploys run one at a time per checkout, and a waiting one is replaced by a newer one.
3. In the served clone, Madstack runs `git pull`, then the runbook steps. Watch it under **Recent Deployments** on **Deploys, Activity**, or open **View Log** in the Runbook panel on the Deploy tab.
4. When dev looks right, open a pull request from `dev` into `main` and merge it. That is a deliberate, manual step.
5. What happens on `main` depends on the scenario: the host deploys it (Vercel, GitHub Pages), or the live config runs.
   The project then shows the new release according to **What counts as released?**.

If the webhook does not arrive, **Catch missed webhooks** deploys the change anyway after the grace period. **Pull Now** on the
Git Sync card starts a deploy by hand.

### The runbook recipe

*Madstack can make this runbook for you:* **Apply recipe** in the Runbook panel (or `POST /api/v1/runbooks/{id}/recipe`) builds the steps below from a few values, for a static site, a Node app under pm2 or a Docker Compose app. Edit a step by hand and the runbook becomes a plain runbook. The steps below are what those recipes produce.

For most Node apps, three steps are enough:

1. **install**
2. **restart** (the dev server's pm2 process)
3. **health_check**

Add **build** between install and restart if the app is built before it is served (for example with `vite preview`; not needed for the Vite dev server). If the app has a database, add
**migrate** after install.

**Health check for a single-page app.** A React or Vite app answers every address with the same small HTML file, and its
page text is drawn later by JavaScript. A check for words that users see ("Welcome") will never find them. Check for what is
in the HTML itself: the mount point. For an app with `<div id="root"></div>`:

- URL: `http://localhost:<dev-port>/`
- Expected HTTP status: `200`
- The page must contain: `id="root"`

That fails when the server is down, when it serves an error page or a maintenance page, and when it serves the wrong
folder, which is the failures that matter after a deploy. For a server-rendered app or an API, check for text that is really
in the response, or use a `/health` route.

Keep the default of 3 retries or raise it (a Vite dev server can take a while to start; 10 is allowed): the restart step returns when pm2 has restarted the process, not when the
app is ready to answer.

### Webhook setup on GitHub

Do this once per repository (not once per config).

1. In Madstack, open the **Git Sync** page, find the repository under **Webhook secrets**, and click **Reveal secret**.
   Copy it. (You can also copy the **Payload URL** from the Git Sync form: **GitHub webhook settings**.)
2. On GitHub: the repository, **Settings**, **Webhooks**, **Add webhook** (or **Edit**).
3. Fill in:
   - **Payload URL**: `https://heystack-api.example.com/webhooks/git` (your Madstack API address, ending in `/webhooks/git`)
   - **Content type**: `application/json`
   - **Secret**: the secret you copied
   - **Which events**: choose "Let me select individual events" and tick **Pushes** and **Pull requests**
   - **Active** ticked
4. Save. GitHub sends a ping. Back in Madstack, the Webhook secrets row shows whether the last delivery verified.

GitHub must be able to reach that address. Madstack runs on your own machine, so for most home setups this means a public
hostname through a tunnel, as in [section 7](#7-remote-access-cloudflare-tunnel-and-dns).

### Full walkthrough: a Vite/React app called "genuinn"

This is scenario (c) plus a working clone. The app is built with Vite and React. Dev is served on this machine on port
5290 from `~/projects/genuinn-dev`, `main` is deployed to Vercel, and the agent (or you) works in `~/projects/genuinn`.

**1. Prepare the machine** (a terminal on the machine)

genuinn uses npm and is served by the Vite dev server (`npm run dev`), so there is nothing to build.

```bash
cd ~/projects
git clone git@github.com:<owner>/genuinn.git            # working clone
git clone git@github.com:<owner>/genuinn.git genuinn-dev # served clone
cd genuinn-dev
git checkout dev
cp ../genuinn/.env .env        # if the app needs one; each clone has its own copy
npm ci
pm2 start npm --name genuinn-dev --cwd ~/projects/genuinn-dev -- run dev && pm2 save
```

The dev server must listen on port 5290 (set it in the app's Vite config, `server.port`). Open `http://<pi-ip>:5290` to
check it; to reach it from other machines the Vite config also needs `server.host` set so it listens on the network.

Optional, the preview of the working clone on its own port (any way you like to run it on 5291, for example
`pm2 start npm --name genuinn-preview --cwd ~/projects/genuinn -- run dev -- --port 5291`). It is only for you to look at a
branch. Madstack does not touch it. You can leave it out.

*Alternative: serve the built files with `vite preview`.* Use this if you want dev to run the production build. Run `npm ci && npm run build`, then
`pm2 start npx --name genuinn-dev --cwd ~/projects/genuinn-dev -- vite preview --host --port 5290`. Because `vite preview` serves what was built, the runbook then needs a **build** step
(`npm run build`) between install and restart. Everything else stays the same.

**2. Add the project in Madstack**

1. **Add Project**. **Name**: `genuinn`. Type and description as you like.
2. **Local repo path**: leave it **empty**. Madstack will use the Git Sync config's Local path.
3. **Repositories**: add `https://github.com/<owner>/genuinn`, label "Dev (follows dev)".
4. **Hosting Services**: add Vercel with the production address, role Hosting.
5. **Ports**: `5290`, label "dev".
6. **What counts as released?**: **Production deploy (Vercel, GitHub Pages)**.
7. Save.

**3. Connect Vercel** (only if you want its deploy status)

**Settings**, **Integrations**, add Vercel with a token, then **Auto-link projects**. Or, on the project's **Deploy** tab,
link the project in the deployments card.

**4. Configure Git Sync** (project, **Deploy** tab, **Configure Git Sync**)

| Field | Value |
|---|---|
| Repository | `https://github.com/<owner>/genuinn` |
| Local path | `~/projects/genuinn-dev` (the full path, such as `/home/<you>/projects/genuinn-dev`) |
| Watch branch | `dev` |
| Served address | `http://<pi-ip>:5290` (or `https://genuinn-dev.example.com` if you use a tunnel) |
| Restart processes | leave empty (the runbook has a restart step) |
| Enable sync | on |
| Catch missed webhooks | on |

Click **Configure**. Madstack checks that the folder exists, is a git clone and has the branch.

**5. Build the runbook** (Deploy tab, **Runbook**, **+ Add Step**, in this order)

| # | Type | Fields |
|---|---|---|
| 1 | install | (with `package-lock.json` in the repository this runs `npm ci`) |
| 2 | restart | Process manager `PM2`, Process name `genuinn-dev` |
| 3 | health_check | URL `http://127.0.0.1:5290/playground`, Expected HTTP status empty (any 2xx), The page must contain `id="root"`, Retries `10` |

The step list shows the real commands. With the `vite preview` alternative, add a **build** step (`npm run build`) between
install and restart.

**6. Add the webhook on GitHub**

Reveal the secret on the **Git Sync** page and create the webhook as in [Webhook setup on GitHub](#webhook-setup-on-github).

**7. Try it**

1. In the working clone: `git switch -c feature/try-it`, change a line, push, open a pull request into `dev`, merge it.
2. In Madstack, **Recent deploys** on **Deploys, Activity** shows the run: Queued, Running, then Success. **View Log** in the Runbook panel (Deploy tab) shows the pull and the three steps.
3. Reload `http://<pi-ip>:5290` and see the change.
4. When you are happy, open a pull request from `dev` into `main` and merge it. Vercel deploys `main`, and the Releases
   page shows it.

To test without a push, click **Pull Now** on the Git Sync card.

---

## 7. Remote access: Cloudflare Tunnel and DNS

You need a public https address for two things: **GitHub's webhooks reaching Madstack** (so a push deploys by itself) and,
if you want it, **opening Madstack or the dev site from outside your home**. A Cloudflare Tunnel does this without opening
any port on your router. It needs a free Cloudflare account and a domain whose DNS is on Cloudflare. (No domain? Tailscale
Funnel or ngrok work too: Madstack only needs some public https address.) Without it everything still works on your own
network, and Madstack catches a missed push by polling GitHub.

The click-by-click steps are in **Reach your dev box from anywhere (Cloudflare Tunnel)** in
[INSTALL.md](INSTALL.md). In short:

1. **Create the tunnel.** Cloudflare, **Zero Trust**, **Networks**, **Tunnels**, **Create a tunnel**, **Cloudflared**. Copy
   the commands it shows (choose Debian and **arm64** for a Raspberry Pi) into a terminal on the machine. They install
   `cloudflared` as a service; the connector should show **Healthy**.
2. **Route hostnames (this creates the DNS records).** On the tunnel's **Public hostname** tab, add one hostname for Madstack
   (`heystack.example.com`, service **HTTP**, URL `localhost:3001`) and, if you want to open dev sites remotely, one per
   dev site (`<app>-dev.example.com` → `http://localhost:<dev-port>`). Cloudflare adds the DNS record for each.
3. **Tell Madstack its address.** In `~/madstack/config/madstack.env`:

   ```
   MADSTACK_ALLOWED_ORIGINS=https://heystack.example.com
   MADSTACK_URL=https://heystack.example.com
   ```

   then `systemctl --user restart madstack`. Keep `API_HOST=127.0.0.1`: `cloudflared` runs on the same machine.
4. **Add the GitHub webhook** with the payload URL `https://heystack.example.com/webhooks/git` (see
   [Webhook setup on GitHub](#webhook-setup-on-github)).
5. **If you use Cloudflare Access** in front of anything, add a policy with the action **Bypass** (include **Everyone**)
   for the path `/webhooks/git`, and another for `/mcp` if an agent connects from outside. Keep the dev sites and the
   Madstack screens behind Access.
6. **Check.** `~/madstack/bin/madstack-doctor`: its **Remote access** part says whether the public address answers, whether
   `cloudflared` is running and whether GitHub's webhooks can get through.

Dev sites can also be put behind Madstack's small usage proxy so the Dashboard shows when each was last used (optional;
see *Dev sites through the tunnel, and "last used"* in [INSTALL.md](INSTALL.md)).

---

## 8. Tokens, the API and Claude Code

Scripts, the command line and AI agents sign in with **access tokens**, not your password.

1. Open **Settings, Access, API tokens** (`/settings/access`; also in the profile menu), name the token, choose what it may
   do (**Read only**, **Read and deploy**, or more) and create it. It starts with `hsk_` and is **shown once**: copy it then.
2. Use it as a bearer token against the public API, `/api/v1` (the full list is `/openapi.json` on your Madstack):

   ```bash
   HEYSTACK=http://localhost:3001            # or https://heystack.example.com
   TOKEN=hsk_...                              # the token you copied
   curl -s -H "Authorization: Bearer $TOKEN" $HEYSTACK/api/v1/projects
   ```

3. Or use the command line that the installer puts in `~/madstack/bin` (add that folder to your `PATH`, or type the whole
   path): `madstack login` asks for your user name and password and saves a token for you, and `madstack deploy <project>`
   and `madstack runs` start and follow deployments.

Agents should not be given more than they need. **Read only** is enough to look around; **Read and deploy** plus *See
deployment output and script commands* is what the deploy loop needs; *Edit runbook steps* is shell access on your machine,
give it only on purpose. A project must also allow deploying with a token (the project's **Settings**, or **Settings,
Access, Agent access**).

### Connect Claude Code to Madstack (`/mcp`)

Madstack speaks the Model Context Protocol, so Claude Code can list projects, deploy a branch, read why a run failed and
check the machine's health with tools instead of `curl`. It needs sign-in on (`MADSTACK_AUTH=on`, the installer's default).

**A local session** (Claude Code on the machine that runs Madstack, or any machine on your network):

```bash
claude mcp add --transport http madstack http://localhost:3001/mcp \
  --header "Authorization: Bearer hsk_..."
claude mcp list        # heystack should be listed as connected
```

**A cloud session** (Claude Code on the web, or any agent that does not run on your network) cannot reach `localhost` or a
home address. Use the public address from section 7, `https://heystack.example.com/mcp`, with the same `--header` (or enter
the same URL and header where the cloud session lets you add an MCP server). If Cloudflare Access is in front, `/mcp` needs
its **Bypass** policy, or a Cloudflare Service Auth token sent as two more headers: see [INSTALL.md](INSTALL.md),
step 5 of the tunnel section.

Then ask the agent "which Madstack tools do you have?". The loop an agent should follow (deploy a branch, check it, read the
logs when it fails), which tools to set to *ask*, and every tool and API call are in [AGENTS.md](AGENTS.md). Each
project's **⋯** menu has **Copy agent instructions**, a short block for your repository's `CLAUDE.md` or `AGENTS.md`.

---

## 9. Troubleshooting

### The Deploy tab says "No local copy" / "No local path set", but I did configure Git Sync

The card says this only when the project has neither a **Local repo path** (Edit Project) nor a **Git Sync config**. Saving,
editing or deleting a Git Sync config updates the card at once. If it still says so, check that the config was really saved on
the Deploy tab (it appears under **Git Sync**), and that the project is the one you configured.

### Madstack says the local path is invalid

"directory does not exist" or "not a git repository": the Local path (or Local repo path) must be an existing clone on the
machine where Madstack runs. Use the full path, not a relative one. "Branch not found locally or on origin": the Watch branch
must exist; push it first, or `git fetch` in the clone.

### Pushing does nothing

Check in this order:

1. **Enable sync** is on for the config.
2. **Deploys, Activity, Webhook secrets**: if the row says the last delivery was refused, the secret in GitHub does not match.
   Reveal it again and paste it into the webhook. After a rotation, update GitHub within 24 hours.
3. **GitHub, Settings, Webhooks, Recent Deliveries**: the response should be `202` (queued) or `200`. No delivery means GitHub
   cannot reach the address (tunnel down, Access in the way: see the Bypass policy above).
4. The pushed branch must be the config's **Watch branch**. A push to another branch is answered with "skipped" and changes
   nothing.
5. Run `madstack-doctor`.

If the webhook is missing, **Catch missed webhooks** deploys after the grace period. A checkout that is not on its watch branch is not polled.

### The run says it ended after `git pull` failed

The folder has local changes that conflict, or is on a different branch, or the machine cannot reach GitHub. This is why the
served clone should be touched only by Madstack. Look at the run's first row (`git pull`) in the deployment log. **Force resync**
makes the checkout identical to GitHub's branch and discards local commits and changes.

### The app does not reload after a deploy

You have a runbook but no **restart** step. Once a runbook has steps, the config's Restart processes are not used. Add a
restart step.

### The health check fails on a single-page app

The page text is rendered by JavaScript, so the HTML does not contain it. Use `id="root"` (or your mount point) as "The page
must contain", and expected status `200`. See [the recipe](#the-runbook-recipe). The failure message of the run says what the
check saw: the status, or the first characters of the page.

### The health check fails right after restart

The app needs a few seconds. Raise **Retries** (up to 10) or **Timeout (ms)**. Between attempts Madstack waits 2, 4, 6 and up
to 10 seconds.

### "Unable to resolve install command — package manager not detected"

There is no lockfile Madstack recognises in the Local path (`pnpm-lock.yaml`, `package-lock.json`, `yarn.lock`, and so on).
Commit your lockfile, or use a **script** step with the exact command.

### The build fails but works in my terminal

The step runs without Madstack's own settings in its environment, but also without anything only your shell sets up. A
file the build needs but git does not hold, such as `.env`, must exist in the served clone. Use the run log to see the exact error.

### Two deploys seem to collide

They do not run at the same time: one deploy runs at a time per folder, whoever started it. A newer push replaces a waiting
one, which is then shown as *Skipped* with the note "Replaced by a newer push".

### A run stays "Running" for a long time

A script step that starts the deploy in the background (the way the live Madstack deploys itself) keeps the run Running until
the script reports how it ended. Otherwise, a run left over by a Madstack restart is marked failed with "Madstack stopped while
this run was in progress".
