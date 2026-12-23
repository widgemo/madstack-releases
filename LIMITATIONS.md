# What Madstack does not do (yet)

Madstack is in beta. This page is the honest list, so you can decide before you install. Items marked *planned* are on the
roadmap; the rest are choices.

## Deploying

- **It serves nothing itself.** Madstack pulls a branch into a folder on your machine, builds it and restarts the program you
  already run there (PM2 or systemd). Your app's port, proxy and domain are yours. Restarting Docker containers is not
  supported.
- **One checkout and one watched branch per repository.** There are no separate preview environments for every feature branch
  or pull request yet (*planned*). Today the box shows one version of a project: your `dev` branch.
- **Rollback puts the code back, not the database.** Migrations that already ran are not undone.
- **Runbooks run commands on your machine.** That is the point, and it is why access is limited: tokens for scripts and AI
  agents are *read only* or *read and deploy*, deploying with a token must be allowed per project, and force-resync, rollback
  and changing steps need full access.
- **A step that runs too long is stopped with what it started, except what left its group.** After its time limit (5 minutes)
  a runbook step's whole process group gets `SIGTERM`, then `SIGKILL` 10 seconds later. A program that the step started in a
  session of its own (`setsid`, `nohup` with `setsid`, a daemon such as pm2's) is not in that group and keeps running.
- **Webhooks: GitHub and Bitbucket.** GitLab webhooks are not supported.

- **PR checks run as Madstack's own user.** When switched on (off by default), a pull request's steps run in a folder of their
  own with a cleaned environment and no secrets, but as the same Linux user as Madstack, so they could read files that user can
  read (other projects' `.env` files, `~/.ssh`). Pull requests from forks are skipped unless you allow them per check runbook.
  Running checks as another user or in a container, and a memory cap per run, are not there yet. A program a step starts in a
  session of its own (`setsid`, a daemon) is not stopped with the step. Not available in the Docker image. The test summary of a run reads only what its steps printed, in JUnit XML, Vitest or Jest
  form (the last 50 KB of each step's output): a JUnit file written to disk, another runner's own format, or failures cut off
  the front of a very long output are not in it (the counts still come from the runner's last lines).
- **PR check results on GitHub are commit statuses, GitHub only.** They need the GitHub integration and a token with *Commit
  statuses: read and write*. A status is tried again only briefly (three attempts within about 5 seconds); one that still cannot
  be sent is not sent later, so a required check can stay *pending* until the next run. While Madstack is stopped, new pull
  requests stay *pending* too. A check runbook deleted while its check waits or runs may leave that commit's status *pending*.
  They are statuses, not GitHub "check runs" (no annotations or summary on GitHub's Checks tab).

- **Saved commands run as Madstack's own user, with full shell access.** A project's **Commands** tab runs a saved command on
  this machine like a runbook step (same user, same environment, same time limit and stop), so only people and tokens that may
  edit runbook steps can run one. Only the last 100 KB of a run's output is kept, and a program the command starts in a session
  of its own (`setsid`, a daemon) is not stopped by **Cancel**. The terminal panel draws a command's output in a terminal
  emulator (colours, box drawing, cursor movement) but is not interactive: a command cannot ask for input (it gets none) and
  full-screen programs (`top`, `vim`) do not work. Commands get a real pseudo-terminal (colours, the panel's width) only where
  the optional `node-pty` package is installed, which needs a compiler (a source checkout); the downloadable package and the
  Docker image run commands with pipes and colour and width hints instead. Typing your own shell command there is off by default and, when switched on, needs
  the same permission as editing runbook steps; the public API and MCP run saved commands only. In the Docker image a command runs
  inside the container, so it only sees the folders mounted there.

## Providers

- **Integrations are read only.** Madstack reads projects and deployments from Vercel, Netlify, Cloudflare (Workers and Pages),
  Render, Railway and Fly.io; it does not create DNS records or tunnels for you (the guide shows how to set up a Cloudflare Tunnel by
  hand). Deployment history (and "what is live") needs Vercel, GitHub Pages or Cloudflare today; the others list projects only.
  A Cloudflare Worker's commits and branch previews come from Workers Builds: a Worker deployed another way shows its versions
  without commits. The status of a project hosted elsewhere is taken from its hosting provider only where Madstack reads pm2 (not
  in the Docker image).
- **The pull request comment and deploy status are GitHub only**, and need a token with *Pull requests: read and write*
  (the comment) and *Deployments: read and write* (the deploy status). Deploy status is switched on per runbook (off for a
  new one). A GitHub write is tried again only briefly (three attempts within about 5 seconds); a status that still cannot
  be sent is not sent later.
- **Local mirrors cover the pull, not the rest of a deploy.** With **Git Sync local mirrors** on, a deploy pulls from a copy on
  this machine when GitHub is down, but steps that need the network themselves (installing packages, a deploy script that
  fetches from GitHub) can still fail, and the deploy's status and comment on GitHub are not sent while it is down. A mirror is made in the
  background the first time, so a deploy before that pulls from GitHub; it uses extra disk (about the size of the
  repository's history) and holds branches and tags only.
- **GitHub availability is a best guess.** It trusts GitHub's public status page (which can lag behind an outage by some
  minutes) and Madstack's own recent calls (Madstack does not call GitHub often, so a problem can take a few minutes to show).
  A network problem on this machine shows as "GitHub unavailable" when Madstack's own calls count. GitHub Enterprise Server
  has no public status page; point the setting at another Statuspage site or switch the feature off.

## Running it

- **A Docker install is the dashboard, not the deployer.** A container cannot see your project folders, so Git Sync
  deployments, Pipeline, port checks of your apps and the scanner need the installer. [DOCKER.md](DOCKER.md) has the table.
- **Watching backups needs the same machine, or a report.** Madstack only *watches* backups and jobs (it never runs or restores them). Looking at a folder, a status file or a command works for the installer; a Docker install cannot see the host, so a job there reports in itself with `curl` ([JOBS.md](JOBS.md)).
- **Host health is for the native install.** Inside a Docker container the disk, drives and temperature belong to the container, so Health, Machine says it is not available and collects nothing. Temperature and the power and throttling flags are read from the Raspberry Pi (and any machine that reports a CPU temperature); other machines simply do not show them.
- **Early warnings are rules with fixed kinds, and the kernel ones need the logs.** The alert rules (low memory, memory and I/O pressure, swap, a hung task, an out-of-memory kill, SD card errors, a flapping network link, the Cloudflare tunnel down) can be switched off and their limits changed, but you cannot add your own kind. The kernel ones need Madstack to read `/var/log/kern.log` and `/var/log/syslog`, or, on a host without those files, the systemd journal (the user Madstack runs as must be in the `systemd-journal` group). The log patterns themselves (hung task, SD card, disk I/O error, read-only remount, out of memory, memory pressure, thermal throttling, watchdog reset) can be switched off and given a severity, but you cannot add your own pattern. The "biggest processes by memory" in a memory alert is resident memory read once when the alert fires; it counts shared pages twice and only names the process, not what it was doing. There is no e-mail channel (ntfy and a signed webhook only), and a tunnel that keeps reconnecting or a failed external check is not watched.
- **Memory by program is a reading every 5 minutes, and a hint, not a diagnosis.** It groups processes by pm2 app, VS Code server, Claude Code and so on from what `/proc` shows (names only, never command lines), so a program it does not recognise is listed under its own name. Processes owned by another user (root, PostgreSQL, system services) cannot be looked into in detail, so their memory is an estimate (private pages of each process, plus the shared pages once per program) and the row says *estimated*; the total can be a few percent away from what the machine reports as used, and part of the machine's used memory (the kernel's own) belongs to no program. *Growing* needs about 8 readings and only says the memory mostly kept rising over the range, not why; *possibly left over* is a guess from a missing folder or a lost parent. Madstack never stops a program for you.
- **Host metrics over time are Linux only and best effort.** The sampler reads `/proc` and `/sys`; a machine or kernel without something (pressure information, zram, a CPU temperature) simply shows it as unavailable. Watchdog resets, kernel hung-task and SD card errors and out-of-memory kills come from `/var/log/kern.log` and `/var/log/syslog`, which Madstack can read only if its user may (on Ubuntu, the group `adm`); without that those events are not recorded, and the API says so. The history is 24 hours of 30-second samples and 30 days of 5-minute averages by default, and is lost with the database (the numbers are in the backups like everything else).
- **Process watch is for the native install and needs pm2.** The **Processes** page lists pm2 processes (and the systemd services your deployments restart, read only) and can restart, stop or empty the logs of a pm2 process. Inside Docker the processes belong to the container, so it is not available; without pm2 only the systemd services are looked at. It does not look at Docker containers, PM2 clusters on other machines, or processes started any other way.
- **Who stopped a program is worked out, not reported by pm2.** Madstack never stops a program it did not start, and a program started by hand is adopted (shown as running, by *external*). A stop Madstack made is recorded with who and which feature; any other stop is *external stop*, unless every other pm2 process that was running at the previous look has started again since, which Madstack reads as pm2 (or the machine) restarting (*pm2 restart*). That needs Process watch switched on (it keeps the previous look), and with only one or two pm2 programs a deploy that restarts them at the same moment as a `pm2 stop` can be taken for a pm2 restart.
- **"Won't survive a pm2 restart" compares with pm2's saved list file, at most one Process watch round old.** Madstack reads `dump.pm2` in pm2's home (`PM2_HOME`, as pm2 reports it, else `~/.pm2`) and assumes pm2 brings back what it lists, as it was saved (online, or stopped). A program saved since the last round shows as unsaved until the next one (or a page refresh); a list Madstack may not read is reported, not guessed. **Save pm2 list** saves every program pm2 runs, not only one project's (pm2 keeps one list per user). The message naming programs lost to a pm2 restart needs Process watch to have looked shortly before the restart (within the crash window plus an hour); after a longer outage, the restart check after a reboot is what reports apps that did not come back. Automatic saving (`autoSaveOnAdopt`, off by default) only follows Madstack's adoption: a program that was Stopped and is started by hand; a program that is new to pm2 is flagged, not saved.
- **pm2 modules are judged from pm2's module configuration.** A program installed with `pm2 install` is never counted as unsaved: pm2 restores modules from `module_conf.json` in its home, not from the saved list. Madstack reads that file only to see whether the module is listed; when it cannot be read the module's row says so, and it is still not counted as unsaved. A module pm2 does not mark and that does not run from pm2's `modules` folder is treated as an ordinary program.
- **A URL check of a stopped program is matched by its address, not by asking the tunnel.** An address whose host is one of this machine's own addresses (as its network interfaces report them at each check), localhost, 127.0.0.1, ::1 or a name you add counts like its port. Any other address is public: it is only matched to the project's programs when its hosting entry has the Tunnel role or its service is in the list of services served from this machine (Cloudflare and ngrok by default), and only when every program on the project's ports is stopped on purpose. A Cloudflare entry that is only DNS in front of another host can be taken out of that list. A name of the machine Madstack cannot know (its DNS or `.local` name) must be added in Settings. Checks stored before the update are not recomputed.
- **A sign-in page is recognised by rules, and only the ones you have.** An address behind Cloudflare Access is shown *behind sign-in* (not checked, neither up nor down) when its answer matches a rule: a redirect to `*.cloudflareaccess.com` or `/cdn-cgi/access/login`, Access's Managed OAuth header, or Access's name on a 401/403 page. The last two were taken from Cloudflare's documentation, not from a recorded refusal. Another sign-in service (an SSO proxy of your own) is only recognised once you add a rule for it; until then its redirect counts as an answer (up), as before. To check the app itself, Madstack needs a Cloudflare Access **service token** whose ID and secret you put in its `.env` and a **Service Auth** policy on each Access application; only Cloudflare Access's service tokens are supported. With redirects followed, "same site" is worked out from the last labels of the host name (2 by default), not from the public suffix list, so for a name such as `example.co.uk` set it to 3. A runbook's health check steps and post-deploy checks use the same rules and tokens; without a token that gets through, such a step or check is *behind sign-in, not verified* and by default only warns (it does not fail the deploy): choose *fail* in the settings if a deploy you cannot verify should fail.
- **Programs matched by folder or port, and stops on purpose, are worked out by Madstack.** A project whose runbooks name no process gets the pm2 programs that run in its folder or serve its port (when only one project has that port); a program in a shared folder, or on a port two projects list, is not matched. The match is redone every pass, so a program moved to another folder or port changes project. A stop is "on purpose" for `manual`, `external_pm2_stop`, `idle_sleep` and `schedule` (and `pm2_restart` only when the setting says so); the settings apply to checks taken from the moment they change, and checks stored before the update are not reclassified (a red hour from before stays red). pm2 does not say when a program was stopped, so a stop is dated when Madstack first saw it (on the next monitor round, a Refresh or a control action); a start is dated from pm2's uptime.
- **Idle sleep is off by default and only stops what a runbook names.** When switched on, a project is put to sleep (`pm2 stop`) only when its use is tracked ("Last used"), at the next monitor round after its hours (so up to 5 minutes late), and never while a deploy, PR check or saved command runs. Programs matched only by folder or port, systemd services and Docker installs are never put to sleep. Opening a sleeping project's address does not start it yet: the Wake button, an agent (`wake_project`, or `get_served_url` with deploy access) or a script (`POST /api/v1/projects/{id}/wake`) does. A wake waits for the app's port (or, when no port is known, its local address) to answer, up to 5 minutes; an app that never opens a port Madstack knows of is reported as started, not verified. The memory freed by sleeping projects is an estimate from what each program used when last measured. A deploy to a sleeping project with no restart step skips its checks (it stays asleep).
- **"Last used" is a sample, and the tunnel part needs the usage proxy.** Visits from the home network are seen by looking at the connections on each project's port every 30 seconds (with `ss`): a very short visit between two looks can be missed, and an open tab that sends nothing is not a use. Visits through a Cloudflare Tunnel come from `cloudflared` on the same machine, so they are counted only once you point a hostname at the **usage proxy** (off by default; you change the hostname in Cloudflare yourself, Madstack never edits cloudflared). A runbook whose programs serve several ports needs its port chosen for the proxy. Only the newest time is kept (no history). Docker installs have neither the connection check nor the proxy. It is not shown to agents (MCP), `/api/v1` or the CLI yet.
- **"Safe to restart" only knows what Madstack knows.** It counts deployments and PR checks (running or queued) and the job checks Madstack runs itself. It cannot see a backup, an upgrade or any program that runs on its own outside Madstack, and it never restarts the machine. The restart check after a boot needs the native install (it uses the machine's start time); the morning message also works in Docker, without the host lines.
- **Expiry and renewal warnings come from the dates you type.** Madstack does not look up when a domain, a certificate, a
  subscription or a bank link expires; it warns from the **Expires on**, **Renews on**, **Needs re-auth by** and rotation dates
  recorded in the inventory. Days are counted in UTC, and a warning is sent with the monitor's next round after midnight UTC.
- **Environment variable drift compares names Madstack already has.** It reads `.env.example` only from a project's local
  folder (a project with no local copy is compared across environments only), and Vercel variables and GitHub Actions secrets
  only as Vercel and GitHub discovery last recorded them on the project's credentials, so it is as fresh as the last discovery
  run. "Not in .env.example" stands for "unused in code": source files are not read. Vercel custom environments are not compared.
  Values are never compared, so a variable set everywhere with a wrong value is not drift.
- **Cloudflare discovery sees what the API shows.** *Look at Cloudflare now* needs a token with Zone: Read, DNS: Read and
  Cloudflare Tunnel: Read, and runs only when you press it (no schedule). A tunnel whose rules are in a `config.yml` on the
  machine (locally managed) is listed, but where its hostnames go is not visible, so they are not linked to a project. A
  hostname is linked to a project only when its tunnel's local port is a **Port** of exactly one project, on a host listed as
  "this machine" in its settings.
- **Vercel discovery records names, not values, and cannot tell two values apart.** *Look at Vercel now* reads the team set on
  the Vercel integration (or every team the token can see, a setting) and only the names, targets and types of environment
  variables. The same variable name in two Vercel projects becomes two credentials, because Madstack cannot know whether they hold
  the same value. A project is linked to a Madstack project only by its Hosting link, its repository or its name, and not at all
  when two projects match. A renamed Vercel project moves its variables' addresses; a variable's place edited by hand on the
  credential form is matched again by its address and name on the next run. Something gone from Vercel is marked or suggested
  for archiving, never deleted, and only after Vercel answered every list in full.
- **A label or environment you set wins, but the discovered one is not kept beside it.** Discovery leaves a place's label or
  environment you changed alone (a setting, on by default). After *Reset to discovered value* the field keeps your text until the
  next Vercel or GitHub run writes the discovered value; Madstack cannot show that value before then.
- **A GitHub token is chosen by the repository's owner.** Each saved GitHub token covers one owner (an organization or a user). A
  repository whose owner no token covers uses the default token, or nothing ("No GitHub token for owner X"). The owner of a token is
  worked out from the repositories it can see; a fine-grained token that sees no repository yet is taken to cover its user, so type the
  owner if that is wrong. A GitHub Pages hosting integration keeps its own token.
- **GitHub discovery records Actions secret names, not values, and not organisation secrets.** *Look at GitHub now* uses the
  GitHub token saved in Settings, which needs Secrets, Variables, Environments and Actions: Read-only (or the classic `repo` scope)
  to read them; what it cannot read is named. Organisation-level, Dependabot and Codespaces secrets are not read. Variable names are
  written in the repository's notes; their values are never kept. The same secret name in two repositories becomes two
  credentials. A secret removed on GitHub keeps its place in Madstack until you edit it (it is not marked gone).
- **GitHub cannot always say "not found" from "no permission".** GitHub answers "not found" for a private repository a token
  cannot see. When the token can read repository metadata (any fine-grained token), such a repository is reported as "not found:
  moved, renamed or deleted?" (or left out of a fine-grained token limited to selected repositories); Madstack looks for the same name
  under the other owners your tokens cover, but never changes a project's repository address itself.
- **PostgreSQL is required** (15 or newer). The installer can set it up on Debian, Ubuntu and Raspberry Pi OS; there is no
  SQLite option.
- **The installer is for Linux with systemd.** On macOS you start the package by hand; Windows is not supported.
- **One kind of user.** There are accounts and limited tokens, but no roles or teams. Cloudflare Access can control who may
  sign in.
- **Messages go to ntfy or a signed webhook.** There are no built-in e-mail, Slack or Discord channels yet (*planned*); a
  webhook plus a small bridge covers them.
- **AI questions use Anthropic, OpenAI, Ollama or an OpenAI-compatible endpoint** (for example a gateway in front of
  Ollama on your own network, LM Studio or vLLM) with your own key, or none for a local endpoint.
- **Ollama: what Madstack knows about a model comes from Ollama.** Whether a model can call tools and how much it can read
  are what Ollama reports for it. An older Ollama that does not report tool support is treated as "cannot call tools"
  until Test connection has tried. Ollama's tool support was built from its documentation, not yet checked against every
  Ollama version. The context size is sent to Ollama with every question (8,192 tokens unless you set it, never more than
  the model's maximum); a large context needs much more memory on the machine that runs Ollama, and Ollama may then
  answer slowly or fail to load the model. Ollama through its OpenAI-compatible `/v1` address cannot be told the
  context size; choose the kind *Ollama* for that.
- **Small local models look data up only when allowed two or more model calls.** With the *Small local model* limits at
  their default of one call per question, the data is sent with the question even when the model can call tools.
- **A small local model gets less to work with.** Madstack checks each question fits the model's context size (8,192
  tokens unless you set it, or the size the endpoint reports), leaves out older data about the machine first, and refuses
  with one sentence when it still does not fit. The size is an estimate (about 3 characters per token), so it errs on the
  safe side. Many small models cannot call tools; Madstack then sends the data with the question instead.
- **Slow models: answers are not streamed.** Questions from Ask (⌘K / Ctrl+K) and `madstack query` run in the background and
  may take up to *Time per question* (120 seconds for a small local model by default, at most 300 unless you raise it). The
  page shows what the question is doing, but not the answer as it is written: it appears when the model has finished.
  Questions waiting or running are kept in memory, so restarting Madstack forgets them (ask again). A question asked through
  `GET` or `POST /query` in one request is limited to 85 seconds, so a tunnel does not cut it off.
- **Some endpoints do not report token counts.** Those questions count as 0 tokens towards the daily limit, and no cost
  estimate is made for them. Cost estimates come only from prices you type in; Madstack has no price list.
- **OpenAI's reasoning models** (o-series and similar) spend part of the answer limit on thinking; if answers come back
  cut short, raise *Answer length* in Settings, Integrations, AI limits, or choose a non-reasoning model (the default is
  `gpt-4.1-mini`).

## About the software

- **Free and open source (AGPL-3.0).** Pro features are free during the beta; the public source repository is coming with the public beta (see [License](README.md#license)).
- **Beta.** It runs the author's own projects every day, but it has had few other users. Back up (the installer does it
  daily), read the release notes before updating, and tell us what breaks ([BETA.md](BETA.md)).

- **The Cloudflare tunnel check sees what one request and cloudflared's metrics show.** It needs cloudflared's metrics endpoint for connections and reconnects (see the README, *The Cloudflare tunnel*; Madstack never edits cloudflared's configuration), and an address behind Cloudflare Access only proves the tunnel if Access lets the path through (a bypass for `/health`) or the path is one where Madstack itself answers. An Access login page is reported as "not proven", not as up. It looks at one tunnel, on this machine or through one public address; it does not know other tunnels, other hostnames or Cloudflare's own outages.
