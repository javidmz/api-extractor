---
name: api-discovery
description: Discover the backend API endpoints a public website uses, by combining static analysis of its JS bundles (curl + grep) with live browser exploration via playwright-cli devtools network capture. Use when asked to "find/discover/extract/list the APIs" a site uses, "what backend does this site call", or to map a public site's API surface for research/integration purposes.
allowed-tools: Bash(curl:*) Bash(playwright-cli:*) Bash(npx:*) Bash(grep:*) Bash(sort:*) Bash(mkdir:*) Bash(xargs:*)
---

# API Discovery

Map the backend API surface of a **public** website using two complementary phases. Static
analysis gives breadth (every endpoint string the client code knows about, including rarely-used
ones). Dynamic exploration gives ground truth (what the site *actually* calls while in use,
including runtime-configured base URLs and websockets that static grep can't see).

## Scope & ground rules

- **Public sites only.** Do not load saved auth state, cookies, or credentials. Skip anything
  that requires login.
- **Be polite.** Bounded number of requests/interactions — this generates real traffic against a
  live site. Don't parallel-hammer or loop indefinitely.
- **Don't perform side-effecting actions.** No submitting forms that place orders, send messages,
  sign up, delete data, etc. Read-only browsing (nav, search, filters, pagination, detail views).
- If the site requires a login wall to see anything useful, report that and stop — this skill
  doesn't currently handle authenticated discovery.

## Workflow

1. **Phase 1 — Static analysis** (cheap, do this first): download the homepage HTML and its JS
   bundles, grep for API base URLs and endpoint path strings.
   See [references/static-analysis.md](references/static-analysis.md).

2. **Phase 2 — Dynamic exploration**: open the site in playwright-cli, capture the baseline
   network requests, then "play around" (bounded interaction loop) to trigger lazy-loaded
   endpoints, and capture any websocket connections.
   See [references/dynamic-exploration.md](references/dynamic-exploration.md).

3. **Filter noise**: drop analytics/ads/CDN/font/monitoring domains and non-XHR/fetch resource
   types from both phases. See [references/noise-filtering.md](references/noise-filtering.md).

4. **Merge & report**: combine both phases into one inventory, deduplicated by host + path
   pattern. Call out:
   - Endpoints found in **both** phases (confirmed in active use)
   - Endpoints found only **statically** (present in code, not triggered during exploration —
     may be admin/edge-case routes)
   - Endpoints found only **dynamically** (runtime-configured, not visible as literal strings —
     often the real API base URL or websocket feeds)

   Present as a table grouped by host: `Host | Path/pattern | Method | Source (static/dynamic/both) | Notes`.

## Context management

Both phases produce verbose intermediate output (full JS bundles, network request dumps,
snapshots). Keep that out of the final report — only the merged endpoint table and a short
methodology note should reach the user. For large sites (many JS chunks, long exploration
sessions), consider delegating Phase 1 and/or Phase 2 to a subagent via the Agent tool and
having it return just the distilled endpoint list.
