# Dynamic Exploration (playwright-cli)

Goal: capture the network traffic a site *actually* generates — including runtime-configured API
base URLs, lazy-loaded routes, and websockets that static analysis can't see.

## 1. Open and capture the baseline

```bash
playwright-cli open "<URL>"
playwright-cli run-code "async page => { await page.waitForLoadState('networkidle'); }"
playwright-cli --raw requests
```

`requests` lists everything loaded so far (numbered). Note the count — this is your baseline.
Many sites never go fully "networkidle" (polling, websockets); if the wait times out, proceed
anyway.

## 2. Start a websocket listener (do this once, right after open)

```bash
playwright-cli run-code "async page => {
  globalThis.__wsLog = globalThis.__wsLog || [];
  page.on('websocket', ws => {
    const entry = { url: ws.url(), frames: 0 };
    globalThis.__wsLog.push(entry);
    ws.on('framesent', () => entry.frames++);
    ws.on('framereceived', () => entry.frames++);
  });
  return 'listening';
}"
```

Read it back later with:

```bash
playwright-cli run-code "async page => globalThis.__wsLog || []"
```

(If `globalThis` doesn't persist across `run-code` invocations in this session, attach the
listener and read the log in the *same* run-code call at the end of the session instead.)

## 3. Explore — "play around" with a budget

Take a snapshot to find interactive elements, then interact in roughly this priority order.
**Default budget: ~12-15 interactions or 3-5 minutes, whichever comes first.** Stop early if 3
consecutive interactions produce no new XHR/fetch requests.

1. **Primary navigation** — click main nav tabs/links (same-origin only)
2. **Search** — type a short generic query into any search box and submit
3. **Filters / sort / dropdowns** — toggle a filter, change a sort order
4. **Pagination / infinite scroll** — click "load more" or scroll to bottom of a list
5. **Detail views** — click into one list item to reach a detail page, then `go-back`
6. **Expandable content** — open an accordion/tab/modal that reveals more data

```bash
playwright-cli snapshot
playwright-cli click e12
playwright-cli run-code "async page => { await page.waitForLoadState('networkidle', { timeout: 5000 }).catch(() => {}); }"
playwright-cli --raw requests
```

After each interaction, compare the new `requests` output against the previous count/URL set.
For each **new** request of type `xhr`/`fetch`, record:
- method + full URL
- what interaction triggered it

**Avoid**: anything that submits data (forms, "buy"/"order"/"send" buttons), opens external
origins, login/signup flows, or destructive actions (delete/remove).

## 4. Inspect interesting requests

For new unique host+path patterns, get full details:

```bash
playwright-cli request <n>
```

This should show method, request headers/body, status, and response — useful for confirming
JSON envelopes, auth header names (even if you don't have a token), and response shapes.

## 5. Clean up

```bash
playwright-cli close
```

## Notes

- If the site is a SPA where most content loads via client-side fetch, the *first*
  `networkidle` wait after `open` often captures the bulk of the "API surface" already —
  exploration mainly adds search/filter/pagination/detail endpoints.
- If `requests` output is very long, use `--raw` and pipe through `grep`/filtering rather than
  reading the full snapshot each time.
