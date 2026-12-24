<div align="center">

# Git-Notify

### Pushes and new pull requests, delivered to Discord.

Git-Notify is a small Node.js webhook relay for GitHub and Gitea. It verifies signed webhook requests when a shared secret is configured, formats supported events as Discord embeds, and forwards them to an incoming Discord webhook.

[![GitHub stars](https://img.shields.io/github/stars/DeadIndian/Git-Notify?style=flat-square)](https://github.com/DeadIndian/Git-Notify/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/DeadIndian/Git-Notify?style=flat-square)](https://github.com/DeadIndian/Git-Notify/commits/main)
![Node.js 18+](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=node.js&logoColor=white)

**[Quick start](#quick-start)** · **[Configuration](#configuration)** · **[Report an issue](https://github.com/DeadIndian/Git-Notify/issues)**

</div>

---

## Table of contents

- [Features](#features)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Configure GitHub](#configure-github)
- [Configure Gitea](#configure-gitea)
- [Run as a systemd service](#run-as-a-systemd-service)
- [Troubleshooting](#troubleshooting)
- [Project layout](#project-layout)
- [Contributing](#contributing)
- [License](#license)

## Features

- Receives **GitHub push** and **Gitea push** webhooks.
- Receives **new GitHub pull requests** through a separate endpoint.
- Validates GitHub and Gitea HMAC signatures when `WEBHOOK_SECRET` is set.
- Sends Discord embeds with repository, branch, author, commit, and comparison details.
- Retries once when Discord rate limits the request.
- Stores no event data; there is no database to configure.
- Includes a health endpoint and a systemd unit file.

> **Heads up:** every delivered push and pull request notification includes an `@everyone` mention. Discord mention parsing is explicitly enabled in the payload.

## How it works

```text
GitHub push ───────────▶ POST /webhook/github ─┐
GitHub pull request ───▶ POST /webhook/pr ─────┤
Gitea push ────────────▶ POST /webhook/gitea ──┴──▶ validate, format ──▶ Discord
```

The server keeps the raw JSON request body so it can verify provider signatures. GitHub push and Gitea push events are sent to the main Discord webhook. New GitHub pull requests are sent to `DISCORD_PR_WEBHOOK_URL` when set, or to `DISCORD_WEBHOOK_URL` otherwise.

The handlers respond with `401` for an invalid signature and `502` when Discord could not accept a notification. Unsupported event types and events excluded by the pull request allowlist are acknowledged with `200` and ignored.

## Quick start

### Requirements

- Node.js 18 or newer
- A Discord incoming webhook URL
- A public HTTPS URL for GitHub or Gitea to reach this service (a tunnel is useful for local trials)

### Install and run

```bash
git clone https://github.com/DeadIndian/Git-Notify.git
cd Git-Notify
npm ci
cp .env.example .env
```

Edit `.env` and set `DISCORD_WEBHOOK_URL` to your Discord incoming webhook URL. Set `WEBHOOK_SECRET` to a long random value; use that same value in the provider webhook settings. Start the service:

```bash
npm start
```

By default, the service listens on port `3000`. In another terminal, check it:

```bash
curl http://localhost:3000/health
```

Expected response:

```json
{"status":"ok","uptime":12.34}
```

For development, `npm run dev` restarts the server when source files change.

## Configuration

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `PORT` | No | `3000` | Port the Express server listens on. |
| `DISCORD_WEBHOOK_URL` | Yes | — | Discord incoming webhook for push notifications and, unless overridden, pull request notifications. |
| `DISCORD_PR_WEBHOOK_URL` | No | Uses `DISCORD_WEBHOOK_URL` | Separate Discord incoming webhook for GitHub pull request notifications. |
| `WEBHOOK_SECRET` | Recommended | Empty | Shared secret used to validate GitHub and Gitea signatures. Empty disables signature validation. |
| `PR_REPO_NAMES` | For pull request alerts | Empty | Comma-separated exact `owner/repo` names allowed to send new pull request notifications. Empty means all pull requests are ignored. |

Create your local environment file from the template:

```bash
cp .env.example .env
```

Do not commit `.env` or share Discord webhook URLs. A Discord webhook URL grants the ability to post to its channel.

## Configure GitHub

Create a webhook in the repository under **Settings → Webhooks → Add webhook**.

### Push notifications

- **Payload URL:** `https://your-host.example/webhook/github`
- **Content type:** `application/json`
- **Secret:** the value of `WEBHOOK_SECRET`
- **Events:** **Just the push event**

### Pull request notifications

Create a second webhook:

- **Payload URL:** `https://your-host.example/webhook/pr`
- **Content type:** `application/json`
- **Secret:** the same value of `WEBHOOK_SECRET`
- **Events:** select **Pull requests**

Then set `PR_REPO_NAMES` to the exact repository name, for example:

```env
PR_REPO_NAMES=DeadIndian/Git-Notify
```

The pull request handler notifies only when a PR is opened. It ignores reopened, synchronized, closed, and other pull request actions. GitHub's initial `ping` delivery is acknowledged without a Discord notification.

## Configure Gitea

In the repository, open **Settings → Webhooks → Add Webhook → Gitea**:

- **Target URL:** `https://your-host.example/webhook/gitea`
- **POST Content Type:** `application/json`
- **Secret:** the value of `WEBHOOK_SECRET`
- **Trigger On:** **Push Events**
- **Active:** enabled

Use an address the Gitea server can reach. `localhost` works only when Git-Notify and Gitea share the same host and network namespace. Save the webhook and use Gitea's test delivery to check the connection.

## Run as a systemd service

The included [`git-notify.service`](git-notify.service) expects the app and `.env` at `/opt/git-notify`. On a system with systemd, Node.js 18+, and npm installed, install the app files and production dependencies there:

```bash
sudo install -d -m 0755 /opt/git-notify
sudo cp -r src package.json package-lock.json /opt/git-notify/
sudo install -m 0600 .env /opt/git-notify/.env
cd /opt/git-notify
sudo npm ci --omit=dev
sudo cp /path/to/Git-Notify/git-notify.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now git-notify
sudo systemctl status git-notify
sudo journalctl -u git-notify -f
```

Replace `/path/to/Git-Notify` with the location of your checkout. The supplied unit does not set a dedicated `User=`, so systemd runs the service as root by default. For a long-running internet-facing deployment, edit the unit to run as a dedicated unprivileged service account and update the file ownership and paths accordingly.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Server exits at startup | `DISCORD_WEBHOOK_URL` must be set in `.env`. |
| GitHub or Gitea returns `401` | Confirm the provider secret exactly matches `WEBHOOK_SECRET` and that the delivery includes the signature header. |
| Pull request delivery returns `200`, but no Discord message appears | Confirm the event is a newly opened PR and its exact `owner/repo` name is in `PR_REPO_NAMES`. |
| GitHub says delivery failed with `502` | Check the service logs and verify the Discord webhook URL is valid and reachable. |
| Gitea cannot deliver to `localhost` | Configure a host or container address reachable from the Gitea server. |
| No push message appears | Confirm the webhook is subscribed to push events and points to the matching `/webhook/github` or `/webhook/gitea` endpoint. |

## Project layout

```text
src/
  server.js          Express app, middleware, and routes
  config.js          Environment loading and required setting validation
  discord.js         Discord webhook delivery and rate-limit retry
  formatter.js       Push and pull request embeds
  handlers/
    github.js        GitHub push webhook handler
    gitea.js         Gitea push webhook handler
    pr.js            GitHub pull request webhook handler
.env.example         Environment variable template
git-notify.service   systemd unit
```

## Contributing

Bug reports and focused pull requests are welcome. Before opening a pull request, describe the behavior you changed and how you checked it. For a local smoke check, start the server with a configured `.env` and request `/health`.

Open an [issue](https://github.com/DeadIndian/Git-Notify/issues) to report a bug or suggest an improvement.

## License

`package.json` declares the project as MIT licensed. This repository does not currently include a `LICENSE` text file; add one before relying on the license declaration for redistribution.
