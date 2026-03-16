# Research: GitHub Apps for lastwill

> Research notes for building lastwill's PR-opening identity. March 2026.
> Verify specific API endpoints against https://docs.github.com/en/apps before implementing.

## Context

lastwill is a local MCP server that helps AI coding agents (Claude Code, Cursor)
submit work as GitHub pull requests so a human can approve it. The core requirement:
the PR must be opened by a **different identity** than the human maintainer, so the
human can approve their own AI-assisted work without the "approving your own PR"
problem.

---

## 1. GitHub App vs Bot Account vs Personal Access Token

### Personal Access Token (PAT)

A PAT acts as the human who created it. PRs opened with a PAT show the human as
the author. **This defeats the purpose** — you cannot approve your own PR.

**Verdict:** Not viable for lastwill's core use case.

### Machine user / bot account

A second GitHub account used as a "bot." You'd add it as a collaborator,
generate a PAT for it, and use that PAT to open PRs.

**Verdict:** Works technically but **violates GitHub ToS** — individual users
can't maintain more than one free account (ToS Section D.1). GitHub Apps are
the intended solution.

### GitHub App (recommended)

A GitHub App is a first-class integration identity on GitHub. When it opens a PR,
the PR author is `app-name[bot]` — a distinct identity from the human. The human
can approve PRs opened by the app.

- Granular permissions — request exactly `contents:write` and `pull_requests:write`
- Short-lived tokens (1 hour) — no long-lived credentials to leak
- The `[bot]` suffix makes the identity visually distinct in the GitHub UI
- Works for single-maintainer repos — the owner can approve the app's PRs
- Each installation is scoped to specific repos

**Verdict:** This is the right choice for lastwill.

---

## 2. GitHub App Setup

### Manual registration

Go to `Settings > Developer settings > GitHub Apps > New GitHub App`.

Required fields:
- **Name:** `lastwill` (must be globally unique on GitHub)
- **Homepage URL:** repo URL or any placeholder
- **Webhook:** **Uncheck "Active"** — lastwill doesn't need webhooks. It's a
  local tool that pushes on demand, not a server listening for events.
- **Permissions:**
  - `Contents: Read & write` — push branches
  - `Pull requests: Read & write` — create and update PRs
  - `Metadata: Read-only` — automatically granted
- **Where can this app be installed:** "Only on this account" for personal use

After creation:
1. Note the **App ID** from the app's General settings page
2. Click **Generate a private key** — downloads a `.pem` file
3. Go to **Install App**, install it on your account
4. Select specific repositories (attestament, lastwill)
5. Note the **installation ID** from the URL after installing

---

## 3. Authentication Flow for a Local MCP Server

### The three-step flow

```
Private Key (.pem)
        |
        v
[1] Generate JWT (signed with private key, includes app_id)
        |
        v
[2] POST /app/installations/{installation_id}/access_tokens
    (Authorization: Bearer <JWT>)
        |
        v
[3] Use installation token for Git/API operations
    (Authorization: token <installation_token>)
    Token starts with ghs_, expires in 1 hour.
```

### Using @octokit/auth-app (handles everything)

```typescript
import { createAppAuth } from "@octokit/auth-app";
import { Octokit } from "@octokit/rest";

const octokit = new Octokit({
  authStrategy: createAppAuth,
  auth: {
    appId: process.env.LASTWILL_APP_ID,
    privateKey: fs.readFileSync(process.env.LASTWILL_PRIVATE_KEY_PATH, "utf-8"),
    installationId: process.env.LASTWILL_INSTALLATION_ID,
  },
});

// Token generation and refresh is automatic:
await octokit.rest.pulls.create({ owner, repo, title, head, base, body });
```

For Git push, extract the raw token:

```typescript
const auth = await octokit.auth({ type: "installation" });
// auth.token is the ghs_xxx string
// use: git push https://x-access-token:{token}@github.com/{owner}/{repo}.git
```

### Configuration

| Config | Source | Storage |
|---|---|---|
| `LASTWILL_APP_ID` | App settings page | Env var or config file |
| `LASTWILL_PRIVATE_KEY_PATH` | Downloaded `.pem` file | File path; keep out of git |
| `LASTWILL_INSTALLATION_ID` | URL after installing app | Env var or config file |

Could live in `~/.config/lastwill/config.json` or environment variables in the
MCP server configuration.

---

## 4. Single-Maintainer Repos

**Can a repo owner approve PRs opened by a GitHub App they installed?**

**Yes, unconditionally.** The `[bot]` identity is a completely separate actor.
The human can review, approve, and merge PRs opened by the app. This is the
standard flow for Dependabot and Renovate.

If `dismiss_stale_reviews` is on and the app pushes more commits after approval,
the approval is dismissed — which is the `approved-then-modified` case attestament
already detects.

---

## 5. Probot and Alternatives

**Probot:** Framework for webhook-driven GitHub Apps. Not the right fit —
lastwill is command-driven (the AI agent decides when to submit), not
event-driven. Probot's auth is available separately via `@octokit/auth-app`.

### Recommended stack

```
@modelcontextprotocol/sdk    — MCP server framework
@octokit/rest                — GitHub API client
@octokit/auth-app            — GitHub App auth (JWT + installation tokens)
simple-git                   — git push with token-based auth
```

---

## 6. Rate Limits

5,000 requests per hour per installation. For a personal tool opening a few PRs
per day: effectively unlimited.

Git push uses Git protocol, not REST API — doesn't consume rate limit.

---

## 7. Implementation Plan

### Setup (one-time, ~10 minutes)

1. Create "lastwill" GitHub App with `contents:write`, `pull_requests:write`
2. Disable webhooks
3. Generate and download private key
4. Install on your account, select repos
5. Store App ID, installation ID, key path in config

### MCP tool flow (`submit_pr`)

```
Agent calls submit_pr tool
    → lastwill reads config (app_id, key, installation_id)
    → Create Octokit with createAppAuth
    → Extract installation token
    → git push origin {branch}
    → octokit.rest.pulls.create(...)
    → Return PR URL to agent
```

### What the PR looks like

- **Author:** `lastwill[bot]`
- **Commits:** authored by the human/AI (git authorship preserved)
- **Reviewable by:** the human maintainer (no self-review conflict)
- **attestament classification:** commits classified by git metadata, not by who opened the PR

### Push via git (recommended over API)

Local repo already has commits. `simple-git` sets the remote URL with the
installation token and pushes. Much simpler than reconstructing commits via
the Git Data API.

---

## Open Questions

1. **App naming:** `lastwill` or `lastwill-bot`? Shows as `lastwill[bot]` in UI.
2. **First-run setup:** Should `lastwill setup` walk through app creation?
3. **Branch naming convention:** Enforce `lastwill/feature-name`?
4. **PR description template:** What metadata to include?
