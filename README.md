# API Extractor

A toolkit of **agent skills/playbooks** for reverse-engineering the backend API surface of
public websites — given just a URL, discover what REST/GraphQL/websocket endpoints a site's
frontend actually talks to.

It's written as a [Claude Code](https://claude.com/claude-code) skill set (the `.claude/skills/`
format), but the recipes themselves are plain Markdown instructions built on standard tools
(`curl`, `grep`, and a browser-automation CLI). Any agentic coding assistant that can run shell
commands and follow a written playbook — Claude Code, Cursor, Windsurf, Aider, OpenAI's Codex
CLI, custom LangChain/agent-SDK setups, etc. — can use the same approach; you may just need to
adapt how the agent loads/invokes these instructions (e.g. paste the relevant
`references/*.md` into its context or rules file) and ensure it has access to an equivalent
browser-automation tool.

## What's in here

- **`.claude/skills/api-discovery/`** — the main playbook. It maps a site's API surface in two
  passes:
  1. **Static analysis**: downloads the homepage and JS bundles, then greps for API base URLs,
     `axios`/`fetch` call patterns, and endpoint path strings (works even on heavily minified
     code, since string literals survive minification).
  2. **Dynamic exploration**: opens the site in a real browser (via a Playwright-based
     automation tool), captures the network requests made on load, then "plays around" —
     clicking nav links, searching, paging, opening detail views — within a bounded budget to
     surface lazy-loaded/runtime-configured endpoints and websocket connections that static
     analysis misses.

  The two passes are merged into a single inventory, noting which endpoints were confirmed by
  both methods vs. found by only one (see
  [`references/noise-filtering.md`](.claude/skills/api-discovery/references/noise-filtering.md)
  for how third-party/analytics noise is filtered out).

- **`.claude/skills/playwright-cli/`** — general-purpose browser automation playbook
  (navigation, clicking, forms, devtools network/console capture, etc.) used as the engine for
  the dynamic exploration pass. Any agent with an equivalent Playwright/browser-automation tool
  can follow the same commands. Based on the official `playwright-cli` tool — see
  [playwright.dev/agent-cli/installation](https://playwright.dev/agent-cli/installation) for
  installation and docs.

## When to use this

- **Building an integration against an undocumented API** — find the real endpoints a site's
  own frontend uses before writing a client for it.
- **Understanding a site's architecture** — quickly map which services/subdomains a frontend
  depends on (CMS API, search service, payments, websocket feeds, etc.).
- **Competitive/market research** — see what data a site exposes via its API that might not be
  visible in the rendered UI.
- **Pre-engagement recon for authorized security testing** — enumerate a public site's API
  attack surface as a first step (within the scope of an authorized engagement).
- **Auditing third-party dependencies** — see what external services (analytics, ads, CDNs,
  RPC providers, etc.) a site's frontend talks to.

## Scope & ground rules

This is intended for **public sites only**, using **read-only, non-destructive** exploration:

- No login/session/credential use — sites that require auth to show anything useful are out of
  scope for now.
- No form submissions that place orders, send messages, or modify data.
- Bounded request/interaction budgets to avoid generating excessive traffic against a live site.

Always make sure you have the right to probe a given site's API before doing so.

## Usage

With Claude Code, just ask:

> "Find the APIs used by `https://example.com`"

and it will run the static + dynamic analysis and return a categorized inventory of endpoints
(first-party API, third-party services in use, and a summary of what was filtered out as noise).

With other agents, point them at
[`.claude/skills/api-discovery/SKILL.md`](.claude/skills/api-discovery/SKILL.md) and its
`references/` files as the instructions to follow for the same task.

## Requirements

- An agentic coding assistant capable of running shell commands (Claude Code or similar)
- `curl` (for static analysis)
- A Playwright-based browser automation tool, e.g. `playwright-cli` via `npx` (for the dynamic
  exploration pass)
