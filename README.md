# srvmon

**English** · [Русский](README.ru.md) · [中文](README.zh-CN.md)

[Telegram channel](https://t.me/ArchTeamAI) · [X (Twitter)](https://x.com/askid_mobile)

Self-hosted monitoring panel for your own servers: host metrics and docker containers, an SSH terminal in the browser, an AI agent that works on your servers with your approval, and Telegram alerts. Sign-in is a password plus a TOTP code (Google Authenticator and compatible apps), protected by fail2ban.

The interface is a dark TUI-style dashboard (btop-like) with a green accent. The interface is available in English (default), Russian and Chinese; switch it in settings. The language also applies to Telegram messages and AI agent replies.

![Overview: all servers, containers, hosting payments and active alerts](docs/screenshots/overview.png)

- Architecture: [docs/architecture.md](docs/architecture.md)
- Mockups: [docs/design](docs/design)
- Monitoring server requirements: [docs/server-requirements.md](docs/server-requirements.md)
- Telegram bot where `api.telegram.org` is blocked (e.g. Russia): [docs/telegram-proxy.md](docs/telegram-proxy.md)

## Features

- **Overview.** One table for all servers: CPU, RAM and disk bars, running/total containers (with a mark for failed ones), uptime, RAM size, the next hosting payment and its due date, plus the latest alerts. Filter by group, open a terminal in one click. Hotkeys: `1` overview, `3` terminal, `4` agent, `5` alerts, `6` settings.
- **Metrics and containers.** A small Go agent (`srvmon-agent`) on each server reads CPU, RAM, swap, load, disks, network and uptime from `/proc`, containers through `srvmon-dockerproxy` (a filtered read-only Docker API: no writes, no environment variables of containers), and pushes them to the panel. It buffers for an hour if the panel is unreachable. Metrics are stored in VictoriaMetrics.
- **Server screen.** Per-core CPU, memory, disks, network, processes, containers with status/health/restarts, and syslog + docker logs, all live while the screen is open. Click a container for its CPU and memory history (1h to 7d; usage is read from the container's cgroup on every push, so the history is there even when nobody watches). Each disk shows a fill forecast ("full in ~13h") from a linear regression over the last 6 hours.
- **Disk health (S.M.A.R.T.).** Optional, per server: PASSED/FAILED, temperature, power-on hours, reallocated/pending/uncorrectable sectors (SATA) or wear, spare and media errors (NVMe). The agent reads it itself every 30 minutes without waking sleeping disks; it needs raw read access to the disks, so it is off by default. Turn it on from the server screen (the panel recreates the agent over SSH with `CAP_SYS_RAWIO`, `CAP_SYS_ADMIN` and read-only access to SATA/NVMe block devices), with `SRVMON_SMART=1` for the monitoring host itself (GitHub variable or `.env`), or with the commented lines in `deploy/agent/docker-compose.yml`.
- **Server passport and payments.** Each server keeps a passport: description, project, group, tags, provider, plan, cost with currency and the next payment date. Payments show up in the overview, in Telegram (`/bills`) and as an alert a few days before the due date.
- **Site, port and certificate checks.** Add the server's URLs and ports on its screen; the panel checks them every minute from its own network (HTTP status, TCP connect, TLS handshake), alerts when one is down and when a TLS certificate or the domain registration is about to expire. Domain expiry dates (RDAP, WHOIS for zones without it) sit next to payments in the passport and in `/bills`.
- **Onboarding wizard.** Add a server, verify its SSH host key, log in once with a password or your own key. srvmon creates a `srvmon` user with its own ed25519 key, installs the agent and can disable password auth. The one-time password or key is never stored.
- **Web terminal.** xterm.js ↔ WebSocket ↔ SSH client inside `srvmon-server` ↔ sshd. Tabs, split panes (up to four sessions side by side or stacked), resize, `docker exec` into a container. The AI agent panel sits next to the terminal (`F9` shows or hides it) and works in the context of that server. Private keys never leave the monitoring server; they are encrypted at rest (XChaCha20-Poly1305).
- **Files over SFTP.** A file panel next to the terminal (`F8`): browse, download, upload (drag and drop works too), create folders, rename and delete, with the rights of the `srvmon` user. Every change and download goes to the audit log.
- **Session recording.** Every web terminal session is recorded in [asciinema](https://asciinema.org) format and can be replayed in the panel (pause, seek, 1–8× speed) or downloaded as a `.cast` file. Only output and window resizes are recorded, never keystrokes, so passwords typed at hidden prompts stay out. Output can still contain secrets, so recordings are encrypted with the master key and deleted after the retention period (30 days by default). Recording can be turned off, and the retention and per-session size limit changed, in `[6] settings`.
- **AI agent.** Built on the [pi](https://pi.dev) SDK, any provider (DeepSeek, Anthropic, OpenAI, OpenRouter, Google, Ollama, any OpenAI- or Anthropic-compatible endpoint). Read-only commands run immediately; anything that changes a server waits for your explicit approval. The policy is enforced by `srvmon-server`, not by the model. Each server has its own chat context, chats keep their history, and the model can be picked per chat. Scheduled tasks (cron) report to Telegram, and you can ask the agent from Telegram with `/ask`.
- **MCP server.** Claude Desktop, Cursor and Claude Code connect to `/mcp` with revocable tokens that carry scopes. They get the same tools and the same confirmation of changes in the panel or Telegram.
- **Alerts and Telegram.** Agent offline, container down/unhealthy, restart loops, CPU, disk, disk filling up soon, S.M.A.R.T. problems, sites and ports down, expiring certificates and domains, upcoming hosting payments, fail2ban bans, login attempts. Rules are editable (threshold, duration, level, channel: notify or panel only). Quiet hours in your time zone (critical alerts still go through), ack and mute, 90-day history, an AI diagnosis attached to critical alerts. The bot answers `/status`, `/server`, `/alerts`, `/ack`, `/bills`, `/ask`.
- **More notification channels.** Besides Telegram, alerts can go to email, ntfy, Discord, Gotify, Slack, Matrix, Pushover, generic webhooks and other services supported by [Shoutrrr](https://shoutrrr.nickfedor.com/), each with its own minimum severity.
- **Panel heartbeat (dead man's switch).** Once a minute the panel checks itself and pings an external URL such as [healthchecks.io](https://healthchecks.io). If the panel dies, the pings stop and that service alerts you by email or its own channels.
- **Backups and emergency access.** Scheduled encrypted backups of the panel database to any S3-compatible storage (AWS, Yandex Object Storage, R2, B2, MinIO) with retention and a Telegram alert on failure; the master key is exported separately behind a TOTP code. Your own SSH public keys are kept in `authorized_keys` on every server, so losing the panel never locks you out. See [docs/backup.md](docs/backup.md).
- **Security.** Password (argon2id) + TOTP or backup code, no username; optionally a passkey (Face ID, Touch ID, Windows Hello, security key) when the panel is on HTTPS with a domain name. Rate limiting, an audit log and fail2ban jails for the panel and sshd. On servers, only the `srvmon-dockerproxy` container sees the docker socket, and the `srvmon` user gets limited sudo by default (see [Server access](#server-access)).

## Screenshots

**Server screen**: CPU per core, memory, network, processes, docker containers with health and logs, passport.

![Server screen](docs/screenshots/server.png)

**Web terminal** with the AI agent panel on the right (`F9`).

![Web terminal with the agent panel](docs/screenshots/terminal.png)

**AI agent**: chat, tasks and history, server context and model picker, and the log of confirmed commands.

![AI agent](docs/screenshots/agent.png)

**Alerts**: active alerts, editable rules, quiet hours, Telegram bot and history.

![Alerts and Telegram bot](docs/screenshots/alerts.png)

**Settings**: language, AI provider, protocol, API key, thinking level and the models available in chat.

![Settings: language and AI agent](docs/screenshots/settings.png)

Sensitive data (addresses, payments, chat ids, keys) is blurred in the screenshots.

## Components

| Part | Where | What it does |
| --- | --- | --- |
| `srvmon-server` | `cmd/server`, `internal/` | API, auth, SQLite store, alerts, Telegram bot, SSH gateway, embedded web UI |
| `srvmon-agent` | `cmd/agent`, `internal/agent` | Host and container metrics, push to the server |
| `srvmon-ai` | `ai/` | AI agent (pi SDK) with srvmon tools only, no SSH keys of its own |
| Web | `web/` | React + Vite + Tailwind 4, shadcn-style components, xterm.js |
| Deploy | `deploy/` | Distroless images (amd64 + arm64), compose: Caddy or external proxy, server, VictoriaMetrics, fail2ban |
| CI/CD | `.github/workflows/` | `ci.yml` checks, `release.yml` images to GHCR, `deploy.yml` SSH deploy with rollback |

## Quick start (manual install)

Requirements: a Debian/Ubuntu host with a public IP, a domain pointing to it, ports 80/443 (or your own reverse proxy). See [docs/server-requirements.md](docs/server-requirements.md).

```bash
git clone https://github.com/askidmobile/srvmon.git
cd srvmon
sudo bash deploy/install-host.sh            # installs docker if missing, creates /opt/srvmon
sudo cp -r deploy/docker-compose.yml deploy/Caddyfile deploy/remote-deploy.sh \
  deploy/install-host.sh deploy/fail2ban deploy/nginx /opt/srvmon/
sudo nano /opt/srvmon/.env                  # set SRVMON_DOMAIN=mon.example.com
cd /opt/srvmon && sudo bash remote-deploy.sh latest
sudo docker compose exec -it server /srvmon-server init   # password + QR code for the authenticator app
```

Open `https://<your domain>`, enter the password, then the TOTP code. The monitoring host itself appears in the panel automatically. Add other servers with `+ server` in the panel.

If the host already runs nginx (or another proxy) on 80/443, set `SRVMON_PROXY=external` in `.env`: Caddy is not started, srvmon listens on `127.0.0.1:8088` (`SRVMON_HTTP_BIND`), and you include [deploy/nginx/srvmon.conf](deploy/nginx/srvmon.conf) in your nginx.

Backups: set up S3-compatible storage in settings → backup, then export the master key there (or `docker compose exec server /srvmon-server master-key`) and keep it offline. Backups are encrypted with it and never contain it. Restore steps and emergency SSH keys: [docs/backup.md](docs/backup.md).

## Continuous deployment from your fork

1. Prepare the host as above (`install-host.sh`) and point the domain at it.
2. In GitHub: Settings → Environments → `production`:
   - secrets: `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY` (private deploy key), `DEPLOY_KNOWN_HOSTS` (output of `ssh-keyscan <host>`), optional `DEPLOY_PORT`, `GHCR_PULL_TOKEN`, `AI_API_KEY`;
   - variables: `SRVMON_DOMAIN`, optional `SRVMON_PROXY`, `SRVMON_HTTP_BIND`, `SRVMON_SMART` (`1`: S.M.A.R.T. for the monitoring host), `DEPLOY_PATH` (default `/opt/srvmon`).
   - Restrict the environment to the `main` branch (Deployment branches).
3. Every push to `main`: CI → Release (images `ghcr.io/<owner>/srvmon-server|agent|ai`, tags `sha-xxxxxxx` and `latest`) → Deploy (`docker compose pull && up -d`, waits for the healthcheck, rolls back to the previous tag on failure). Deploy is skipped until `DEPLOY_HOST` is set. Manual deploy of a tag: Actions → Deploy → Run workflow.
4. After the first deploy, once: `cd /opt/srvmon && docker compose exec -it server /srvmon-server init`.

In a fork, replace `ghcr.io/askidmobile/` with `ghcr.io/<your-owner>/` in `deploy/docker-compose.yml` (server, agent and ai images) and in `internal/config/config.go`: Release publishes `sha-*` tags only under your own namespace, and Deploy asks for exactly those tags. The upstream images are meant for the manual install above. If your agent image on GHCR is private, set `SRVMON_AGENT_REGISTRY_USER` and `SRVMON_AGENT_REGISTRY_TOKEN` (PAT with `read:packages`) in `.env` so the wizard can pull it.

Agent updates: the panel installs the agent image of its own release (`SRVMON_AGENT_IMAGE`, pinned to the deployed tag). When an agent reports another version, the panel replaces its container over SSH once per release (`SRVMON_AGENT_AUTOUPDATE=false` turns this off); the overview and the server passport mark outdated agents and have update buttons. Agents installed by hand with `deploy/agent/docker-compose.yml` are updated there with `docker compose pull && docker compose up -d`.

## Adding servers

The add wizard (`+ server`, `#/add`):

1. Name, `host:port`, project, group, tags, description; optionally provider, plan, cost and next payment date.
2. "Check host key": srvmon connects to sshd without logging in and shows the fingerprint. Compare it on the server (`ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub`) and confirm; only this key is accepted afterwards.
3. User (root or with sudo) and a one-time login method: **password**, **my key** (your private key, used once and not saved), or **panel key** (the panel shows its public key and a command to add it to `authorized_keys`).
4. srvmon creates the `srvmon` user (docker group, sudo mode of your choice, see below), installs its key, verifies key login, starts the `srvmon-agent` container with a token in `/etc/srvmon/agent.token` (0600) and optionally disables `PasswordAuthentication`.

Manually, without the wizard:

```bash
docker compose exec server /srvmon-server add-server -name shop-db -group prod -tags db,public
# on the target server, with deploy/agent/docker-compose.yml:
SRVMON_URL=https://mon.example.com SRVMON_TOKEN=a_... docker compose up -d
```

### Hosts without docker (Proxmox VE)

Step-by-step guide (in Russian, with an English summary): [docs/agent.md](docs/agent.md).

On a hypervisor docker is unwelcome (it rewrites iptables/nftables and sits in cgroups next to KVM and ZFS), and an agent in an LXC guest would see the guest, not the node. So the agent also runs as a plain **systemd service**. The wizard's agent mode is `auto` by default: docker when the server has it, a systemd service on a Proxmox VE node without docker (docker is not installed), otherwise docker as before; `docker` and `systemd` force a mode.

- The panel image carries static agent binaries (`/agent/srvmon-agent-linux-amd64|arm64`, built from the same commit) and copies the right one over SSH to `/usr/local/lib/srvmon-agent/`. The server needs no access to GitHub or a registry. `v*` releases also attach the binaries with `SHA256SUMS`.
- The unit runs as root with a read-only view of the host: `ProtectSystem=strict`, `ProtectHome=read-only`, `NoNewPrivileges`, only `CAP_DAC_READ_SEARCH`, `CAP_SYS_PTRACE` and (for S.M.A.R.T.) `CAP_SYS_RAWIO`/`CAP_SYS_ADMIN` with read access to SATA/NVMe block devices, no docker socket. Without docker the containers section stays empty without warnings; logs come from journald when there is no `/var/log/syslog` (Proxmox VE 8).
- Updates work as with containers: the panel uploads the new binary as the `srvmon` user (it owns the binary, which is as powerful as the docker group a container agent needs), the agent notices the swap and exits, systemd starts the new one; if it does not report the panel's version in 90 s, the previous binary is put back. No sudo is needed, which Proxmox VE does not ship.
- Re-running the wizard with another mode replaces the agent: the systemd service removes the panel's agent containers and vice versa.

The **agent token** row of the server passport issues a new token (the panel keeps only a hash, so an existing token cannot be shown). "Reissue on the server" writes it there over SSH; otherwise the panel shows the token once with ready commands, e.g. for the systemd agent, as root:

```bash
curl -fsSL https://mon.example.com/agent/install.sh | SRVMON_TOKEN=a_... sh
```

The old token keeps working until an agent first pushes with the new one, then it is revoked. A server without any agent token is marked **ssh only** instead of offline and does not count in the "up" total.

## Site and port checks

On the server screen the "checks" panel takes one target per line:

| Target | What is checked |
|---|---|
| `https://example.com/health` | HTTP GET, up when the status is below 400 (up to 5 redirects), plus the TLS certificate |
| `http://10.0.0.5:8080/` | HTTP GET |
| `tls://mail.example.com:993` | TCP connect and TLS handshake, plus the certificate |
| `db.example.com:5432` | TCP connect (`tcp://` is optional) |

- Every target is checked once a minute from the monitoring server; a failed check is repeated once after 3 s before it counts as down. Up to 20 targets per server.
- The panel shows status, latency, certificate expiry and the domain registration expiry. History goes to VictoriaMetrics as `srvmon_check_up`, `srvmon_check_latency_ms` and `srvmon_check_cert_days`.
- Domain expiry is looked up twice a day over RDAP (IANA bootstrap) and over WHOIS for zones without RDAP, such as `.ru` and `.рф`. The monitoring server needs outbound HTTPS and TCP port 43 for that.
- Alert rules: "site / port down" for 2 min (crit), "certificate expires in ≤ 14 days" and "domain expires in ≤ 30 days" (warn). Thresholds are editable on the alerts screen.

## Server access

What the panel can do on a managed server, and what it cannot:

- **Agent.** `srvmon-agent` never touches the docker socket. A separate `srvmon-dockerproxy` container (same image, no network, no capabilities, read-only root) holds the socket and serves the agent a unix socket with only `GET /_ping`, `/version`, `/containers/json`, `/containers/{id}/json` and `/containers/{id}/logs`; `Env` is removed from container inspect so secrets in environment variables stay on the server. The host's `/run` (docker and containerd sockets) is hidden from the agent's `/host` view. Panel updates move existing agents to this layout automatically.
- **sudo of `srvmon`.** Three modes, chosen in the wizard and switchable in the server passport: **no sudo**; **limited** (default: `systemctl status/start/stop/restart/reload/…`, `journalctl`, `service`, `docker`; no `sudo -i`, no editing or enabling units); **full** (`NOPASSWD:ALL`, root in the terminal). The panel reads the current mode live with `sudo -n -l`; servers added before this change keep full sudo until you switch them.
- **The honest part.** `srvmon` stays in the `docker` group, and docker access is root-equivalent. Limited sudo guards against mistakes (yours, or a command you approved for the AI agent), not against someone who already controls the panel. That is also how the panel can widen a narrowed sudo again: it writes `/etc/sudoers.d/srvmon` through a one-off container of the agent image, after `visudo -c` on the server.

## Alerts and Telegram

The `[5] alerts` screen (`#/alerts`) shows active alerts with "ack" and "mute 1h", the rules, the Telegram bot, quiet hours and a 90-day history.

- Default rules: agent silent for more than 2 min (crit), container down or unhealthy for 1 min (crit), more than 2 container restarts per hour, CPU > 90% for 5 min, memory > 95% for 5 min (off by default, panel only), disk > 85%, disk full in less than 24 h at its current growth, a S.M.A.R.T. problem (failed self-assessment, pending or uncorrectable sectors, NVMe critical warning, spare or endurance used up; crit), hosting payment due in 3 days or less, a site or port down for 2 min (crit), a TLS certificate expiring in 14 days or less, a domain expiring in 30 days or less, plus events: a fail2ban ban on the monitoring server, password guessing on the panel, a panel sign-in.
- Every rule can be switched off, edited (threshold, duration, level crit/warn/info) or sent to a channel: `notify` (panel, Telegram and the notification channels) or `web` (panel only). `+ rule` adds a new one. Containers that stopped with exit code 0 do not count as alerts.
- Quiet hours (for example 01:00–07:00 in `Europe/Moscow`) hold back notifications until they end; critical alerts are always sent.

Bot setup:

1. Create a bot with [@BotFather](https://t.me/BotFather) (`/newbot`) and copy its token.
2. In the panel: alerts → telegram bot → paste the token → save.
3. Send `/start` to the bot, then click "use this chat" in the panel. For a group, add the bot and send `/start@your_bot` there.
4. "Send test".

If the monitoring server cannot reach `api.telegram.org` (Russian hosting, corporate networks), run a tiny Cloudflare Worker proxy and set `SRVMON_TELEGRAM_API`: see [docs/telegram-proxy.md](docs/telegram-proxy.md).

### Notification channels (Shoutrrr)

The "notification channels" panel on the same screen adds more places for alerts, using [Shoutrrr](https://shoutrrr.nickfedor.com/) URLs:

| Service | URL |
|---|---|
| email | `smtp://user:password@smtp.example.com:587/?from=srvmon@example.com&to=me@example.com` |
| ntfy | `ntfy://ntfy.sh/my-secret-topic` |
| Discord | `discord://token@webhook-id` |
| Gotify | `gotify://gotify.example.com/app-token` |
| webhook | `generic+https://hooks.example.com/srvmon` |

- Each channel has a minimum severity: `crit+` (only critical), `warn+` or everything. An alert with the `notify` channel goes to Telegram and to every enabled channel it qualifies for; quiet hours and mutes apply to all of them.
- The URL holds credentials, so it is stored encrypted with the master key and the panel shows only the service and host. "test" sends a test message; the last send time or error is shown next to the channel, and the header shows `ch: N` with failing channels in red.
- Failed sends are retried three times. Agent task alarms go to the channels as well.

### Panel heartbeat (dead man's switch)

Alerts come from the panel itself, so a dead panel cannot tell you it is dead. The heartbeat closes that gap: once a minute `srvmon-server` checks its database, the alert engine, VictoriaMetrics and the Telegram bot, then pings an external URL. If the panel or its host goes down, the pings stop and the external service raises the alarm through its own channels.

1. On [healthchecks.io](https://healthchecks.io) (free plan is enough) add a check: period 1 minute, grace 5 minutes.
2. In the check's integrations choose where to be alerted: email is on by default, Telegram, ntfy and others are available.
3. In the panel: alerts → panel heartbeat → paste the ping URL (`https://hc-ping.com/<uuid>`) → save, then "ping now".

When a self-check fails for 3 minutes in a row, the panel sends the problems to `<url>/fail`, so healthchecks.io alerts right away and shows what broke. For other receivers (an Uptime Kuma push monitor, your own second server) uncheck "report problems to URL/fail": the panel then just skips pings while something is broken. The URL is stored encrypted with the master key.

Step-by-step setup, including [Better Stack](https://betterstack.com) when the healthchecks.io sign-up email does not arrive: [docs/heartbeat.md](docs/heartbeat.md).

## AI agent

The `srvmon-ai` container (pi SDK, `ai/`) has only srvmon tools: list servers and containers, read metrics and logs, run commands on servers through the SSH gateway, and manage scheduled tasks. It has no SSH keys of its own. The agent lives in two places: the panel next to the terminal in `[3] terminal` (`F9` shows or hides it) and the `[4] agent` screen with the confirmation log.

- **Context.** Pick "all servers" or one server. Each server has its own chat, so the agent opened from a server screen or terminal already knows which host you mean. Chats are kept in "history" and can be continued later.
- **Models.** Any provider from the pi catalog (DeepSeek, Anthropic, OpenAI, OpenRouter, Google, Ollama …) or a custom OpenAI- or Anthropic-compatible URL. Mark several models in settings and switch between them per chat; for reasoning models you can set the thinking level.
- **Command confirmation.** Read-only commands (`docker ps/logs/inspect`, `df`, `journalctl`, `systemctl status` …) run immediately. Anything that changes a server appears as a "⚠ confirm" card and runs only after you press "✓ run". The decision is made by `srvmon-server` (`internal/aiagent/policy.go`), not by the model. Every command and its result goes into the confirmation log.
- **Secrets.** Reading files that usually hold secrets (`.env`, private keys, `/etc/shadow`, `/proc/*/environ`, `~/.aws`, `/run/secrets` …) and commands that query a host they name (`dig`, `host`, `nslookup`, `ping` or `getent hosts` by name) also need confirmation, so a prompt injection in a log cannot leak data through DNS. Recursive `grep -r` and `diff -r` also need confirmation, since they read every file in a directory tree. Command output is masked before it reaches the model: `KEY=value` secrets (passwords, tokens, API keys), credentials in URLs, bearer tokens, known token formats and private key blocks become `***`. Masking is best effort, so it is not the main boundary. That boundary is the OS:
- **Read-only account.** Read-only commands run as `srvmon-ro`, an account in no group and without sudo, not as `srvmon` (the docker group, which is root-equivalent). The panel creates it at onboarding, and on servers added earlier before the first read: as root, through passwordless sudo, or through a one-off container of the agent image when `srvmon` has only the docker group. If `srvmon` has none of those, it is as unprivileged as `srvmon-ro` and runs the reads itself. If the account cannot be set up (for example sshd `AllowUsers`), read-only commands do not run.
- **Docker for reads.** `srvmon-ro` reaches Docker only through the panel. sshd gives the read session a private unix socket, and the panel answers it itself. It passes only GET to container/image/network/volume listings, inspect, logs, top, stats, events, info and df. Container and image `Env` is removed. export, archive, image save, attach and exec never reach the daemon.
- **Symlinks.** Before a read the panel resolves the command's paths on the server, so a symlink to a secret file also needs confirmation.
- **Labelled output.** Output comes to the model labelled as untrusted server data, and the agent is told not to follow instructions in it.

Confirmed commands run as `srvmon`, as before.
- **Tasks.** A request like "every 15 minutes check container restarts, if more than 2 per hour send to Telegram" becomes a task with cron `*/15 * * * *` (UTC). Tasks are listed in the "tasks" tab; a result with an alarm goes to Telegram.
- **Telegram.** The bot sends the agent's commands for confirmation with approve and reject buttons, and `/ask <question>` asks the agent straight from Telegram.
- **Alert diagnosis.** When a critical alert fires, the agent investigates it on its own with read-only commands (container logs, `inspect`, `df`, `journalctl` …) and sends the likely cause, the evidence and a suggested fix as a reply to the Telegram alert; the diagnosis is also shown under the alert in `[5] alerts`, where a "diagnose" button runs it by hand. `srvmon-server` refuses every changing command of a diagnosis without asking (no confirmations), caps it at 12 commands and 5 minutes, runs one at a time, diagnoses the same alert on the same server at most once in 6 hours and keeps hourly and daily limits (4 and 20 by default). Settings → AI diagnosis of alerts: on/off, warnings too, limits and a separate (cheaper) model.

Enable it in the panel: settings → AI agent. Pick a provider (any from the pi catalog or a custom OpenAI/Anthropic-compatible URL), paste an API key (stored encrypted, never returned to the browser), load and select models, then "save and apply". Until something is saved in the panel, `srvmon-ai` uses `SRVMON_AI_PROVIDER`, `SRVMON_AI_MODEL` and `SRVMON_AI_API_KEY` from `.env`.

The agent can list servers and containers, run commands through the SSH gateway and run scheduled tasks. Commands that change a server show up as a confirmation card in the panel and in Telegram and run only after you approve them.

## MCP: Claude Desktop, Cursor, Claude Code

srvmon is also an [MCP](https://modelcontextprotocol.io) server at `https://<your domain>/mcp` (Streamable HTTP). An MCP client gets the same tools and the same confirmation policy as the built-in agent, and the `srvmon-ai` container is not needed for it.

| Tool | Scope | What it does |
|---|---|---|
| `list_servers`, `get_server` | `read` | servers, metrics, containers, recent log warnings |
| `list_alerts`, `list_tasks` | `read` | open alerts, scheduled agent tasks |
| `run_command` | `exec` | a command over SSH: reads run at once, changes wait for you |
| `action_status` | `exec` | state and output of a command that waited for confirmation |
| `create_task`, `delete_task` | `tasks` | scheduled tasks of the built-in agent |

1. Open `[6] settings` → "MCP access", name the token (one per client), pick scopes and an expiry, then press "create token". The token (`smcp_…`) is shown once, together with ready-made configs. Only its hash is stored. Revoke it on the same page.
2. Connect the client:

```bash
# Claude Code
claude mcp add --transport http srvmon https://srvmon.example.com/mcp --header "Authorization: Bearer smcp_…"
```

```jsonc
// Cursor: ~/.cursor/mcp.json (or .cursor/mcp.json in a project)
{ "mcpServers": { "srvmon": { "url": "https://srvmon.example.com/mcp",
  "headers": { "Authorization": "Bearer smcp_…" } } } }
```

```jsonc
// Claude Desktop: Settings → Developer → Edit config (claude_desktop_config.json); needs Node.js
{ "mcpServers": { "srvmon": { "command": "npx",
  "args": ["-y", "mcp-remote@latest", "https://srvmon.example.com/mcp", "--header", "Authorization:${SRVMON_MCP_AUTH}"],
  "env": { "SRVMON_MCP_AUTH": "Bearer smcp_…" } } } }
```

A command that changes a server shows up as a "⚠ confirm" card in the agent panel and in Telegram, marked "MCP <token name>". MCP clients give up on a tool call after about a minute, so `run_command` waits 40 seconds and then answers `pending` with an `action_id`. The command keeps waiting for your decision for 15 minutes, and the client fetches the result with `action_status`. A wrong token counts towards the same per-IP limit as the login and goes to the fail2ban log.

## Local development

```bash
make test                 # go test -race
make dev-server           # API on :8080, data in ./data, cookies without Secure
SRVMON_DATA_DIR=./data go run ./cmd/server init      # password + QR for the authenticator
SRVMON_DATA_DIR=./data go run ./cmd/server add-server -name local -group dev
make dev-web              # Vite on :5173, proxies /api to :8080
SRVMON_URL=http://127.0.0.1:8080 SRVMON_TOKEN=a_... go run ./cmd/agent
cd ai && npm ci && npm test   # AI agent tests with a fake model
```

Without `SRVMON_VM_URL` metrics are not written to VictoriaMetrics, but the latest snapshot is visible in the overview.

## Contributing and security

- How to contribute: [CONTRIBUTING.md](CONTRIBUTING.md)
- Reporting vulnerabilities: [SECURITY.md](SECURITY.md). Please do not open public issues for security problems.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE) at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.

<a id="donate"></a>

## Support the project

If srvmon is useful to you, you can support its development. Donations pay for test servers and further work on the project.

Address for **USDT on the TON network**:

```text
UQAqmiUAf-kCo7pw1HM4KDrf4r8XCAsDDolODnZJnAydZ37O
```

> [!WARNING]
> Send only **USDT** and only on the **TON network**. TON coins, other tokens and transfers from other networks (TRC-20, ERC-20, BEP-20) sent to this address are not credited and may be lost.
