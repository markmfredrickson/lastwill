# lastwill

> Part of **Last Will and Attestament**

An MCP server that helps AI coding agents (Claude Code, Cursor, Copilot) write code that will pass [attestament](https://github.com/TODO/attestament) verification.

## Status

Not yet implemented. This is a placeholder.

## What it will do

lastwill runs as a local MCP server alongside your AI tools. It exposes tools that let the AI agent check — before committing — whether its work meets attestation requirements.

### Planned MCP tools

| Tool | Purpose |
|---|---|
| `check_trailers` | Verify commit has proper `Co-Authored-By` attribution |
| `check_branch_protection` | Verify the target branch has required protection settings |
| `preflight` | Full pre-merge check: "will attestament pass if I merge this?" |
| `suggest_fix` | Given a failing check, suggest what to add or change |

### How it relates to attestament

**attestament** is the auditor — runs in CI after the fact, issues cryptographically signed badges.

**lastwill** is the assistant — runs locally during development, helps you get it right the first time.

Together: *Last Will and Attestament.*
