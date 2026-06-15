# Noise Filtering

Both phases pick up a lot of traffic that isn't "the site's API". Filter these out before
reporting.

## By resource type (dynamic phase)

Keep: `xhr`, `fetch`, `websocket`.
Drop: `document`, `stylesheet`, `script`, `image`, `font`, `media`, `manifest`, `ping`.

Exception: in the static phase, `script` (the JS bundles themselves) is exactly what you grep —
just don't list them as "API endpoints" in the final report.

## By domain (both phases)

Drop requests to common third-party analytics, ads, monitoring, and CDN domains unless the task
is specifically about them:

- **Analytics/tag managers**: `google-analytics.com`, `googletagmanager.com`, `analytics.google.com`,
  `segment.io`, `cdn.segment.com`, `mixpanel.com`, `amplitude.com`, `clarity.ms`, `hotjar.com`,
  `fullstory.com`, `heap.io`, `plausible.io`, `posthog.com`
- **Ads**: `doubleclick.net`, `googlesyndication.com`, `adservice.google.com`, `facebook.com/tr`,
  `connect.facebook.net`
- **Error/perf monitoring**: `sentry.io`, `bugsnag.com`, `datadoghq.com`, `newrelic.com`,
  `browser-intake-*`
- **Support widgets**: `intercom.io`, `zendesk.com`, `drift.com`, `userway.org`
- **Generic CDNs/fonts** (unless they ARE the bundles you're analyzing):
  `fonts.googleapis.com`, `fonts.gstatic.com`, `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`,
  `unpkg.com`
- **CAPTCHA**: `recaptcha.net`, `gstatic.com/recaptcha`, `hcaptcha.com`

## What to KEEP even if it looks like noise

- Subdomains of the site's own domain that look API-ish (`api.`, `gamma-`, `clob.`, `data-`,
  `gql.`, anything ending in `-api`) — these are very likely first-party backend services even
  if the naming looks unfamiliar.
- Blockchain RPC / explorer endpoints, payment processors, or other domain-specific
  infrastructure that the site's own code references directly (e.g. wallet RPC URLs for a crypto
  app) — these are part of "what the site talks to", just call them out as a separate category
  (infrastructure/third-party services) rather than "the site's API".

## Output categorization

Split the final report into:
1. **First-party API** (same domain or clearly-dedicated subdomains) — the main inventory table
2. **Third-party services in active use** (payment, wallet/RPC, search-as-a-service, etc.) —
   short list, not full endpoint detail
3. **Excluded noise** — don't list individually, just note the categories dropped (analytics,
   ads, fonts, etc.)
