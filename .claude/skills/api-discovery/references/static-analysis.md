# Static Analysis (curl + grep)

Goal: find API base URLs and endpoint paths as literal strings in the site's HTML and JS
bundles. Minified JS still contains route strings in plain text — minification doesn't obfuscate
string literals.

## 1. Download the homepage

```bash
curl -s -L -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Safari/537.36" "<URL>" -o /tmp/home.html -w "HTTP %{http_code}, size %{size_download}\n"
```

A browser User-Agent avoids basic bot-blocking. Use `-L` to follow redirects.

## 2. Identify the framework and find script bundles

```bash
grep -oE '(src|href)="[^"]*\.(js|json|css)[^"]*"' /tmp/home.html | sort -u
```

Common patterns:
- `/_nuxt/*.js` → Nuxt.js
- `/_next/static/chunks/*.js` → Next.js
- `/static/js/*.js` → Create React App
- look for `__NEXT_DATA__` or `__NUXT__` inline `<script>` blocks — these contain server-rendered
  initial state and sometimes config (API base URLs, feature flags)

## 3. Download the bundles

For a handful of files, loop with curl. For many (20+), download in parallel:

```bash
mkdir -p /tmp/js
cat chunk_urls.txt | xargs -P 8 -I{} bash -c 'curl -s -L -A "Mozilla/5.0" "https://example.com{}" -o "/tmp/js/$(echo {} | md5sum | cut -d" " -f1).js"'
```

## 4. Extract embedded inline state (if present)

```bash
python3 -c "
import re
html = open('/tmp/home.html', encoding='utf-8').read()
m = re.search(r'<script id=\"__NEXT_DATA__\"[^>]*>(.*?)</script>', html, re.S)
if m:
    open('/tmp/next_data.json','w',encoding='utf-8').write(m.group(1))
"
```

## 5. Grep for API base URLs

```bash
cd /tmp/js
grep -ohE '"https?://[A-Za-z0-9_.-]+([A-Za-z0-9_.~%/{}-]*)"' *.js | sort -u
```

Look for hostnames that aren't the main site domain — these are often the real API hosts
(e.g. `gamma-api.example.com`, `clob.example.com`, `data-api.example.com`). Also look for
`baseURL`, `apiUrl`, `API_BASE`, `endpoint` near string literals.

## 6. Grep for HTTP client call patterns

```bash
grep -ohE '\$?axios\.\$?(get|post|put|delete|patch)\("[^"]*"' *.js | sort -u
grep -ohE 'fetch\(["\x27`][^"\x27`]*["\x27`]' *.js | sort -u
```

Also check for template-literal calls (`` `${base}/path` ``) which indicate dynamically
constructed URLs — note the base variable name and search for where it's defined/assigned.

## 7. Grep for likely endpoint path literals

If the previous steps don't find much (e.g. a huge app with hundreds of chunks), narrow by
keyword instead of scanning everything:

```bash
grep -ohE '"/[a-zA-Z][a-zA-Z0-9/_-]{1,40}"' *.js | sort -u \
  | grep -iE '^"/(api|v[0-9]|markets|events|users?|orders?|search|auth|login|account|items?|products?|posts?|comments?|profile|settings|config)'
```

## 8. Verify candidates

Confirm each candidate endpoint actually responds (read-only GET requests only):

```bash
curl -s -L -A "Mozilla/5.0" "<candidate-url>" -w "\nHTTP %{http_code}\n" | head -c 400
```

A JSON response with a consistent envelope (`{success, data, ...}` or similar) across multiple
endpoints confirms the API base URL and convention.
