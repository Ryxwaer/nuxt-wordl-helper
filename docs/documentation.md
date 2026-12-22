# Documentation

Running log of schemas, server behaviour, and decisions that are not obvious
from the code. Analysis and metrics live in `docs/reports/`; this file is the
"why".

---

## Data collections (MongoDB, database `wordl`)

| Collection | Written by | Contents |
|---|---|---|
| `length_3` … `length_10` | scraper service (external) | Word dictionaries. `letters` array per word, plus `rank` (theme words get `rank: 1`). |
| `query_logs` | `server/api/words.ts` | One doc per solver run: `timestamp`, `query` (the clues), `cached`, `ip`, `country`, `userAgent`, `isMobile`. |

`query_logs` is the only analytics collection. **Page visits are not
recorded** - see the decision below.

Acquisition is not in Mongo. It lives in the nginx-proxy-manager access log -
see the decision below.

Read it with `.venv-skills/bin/python skills/usage_report.py`.

### `query_logs` before and after 2026-08-25

All 4 544 rows predating the `cached` flag were back-filled to
`cached: false` on 2026-08-25 - correct rather than assumed, since the old
handler only ever logged misses. No row is missing the field.

What the back-fill cannot repair is that cache *hits* were never written at
all before that date, so history contains no `cached: true` rows and
undercounts real usage. Compare months spanning the change on the `uncached`
column, not `runs`, or the step change will read as growth. See the decision
below.

---

## Decisions

### Every solver request is logged, with a `cached` flag
*2026-08-25*

Previously the log write was skipped on a cache hit, which was described in
the code as avoiding "spam from repeated clicks". It was not doing that.

The `getWords` cache key is the clues alone, with no user component, so it is
shared across every visitor. A hit meant *somebody* had run that query in the
last 20 minutes, not that this visitor had. So a second person running the
same query inside the window was never recorded at all. The bias is worst
exactly where it matters most: the empty query - no clues entered, 23 % of all
recorded runs - has a single cache key, so at most one empty query per 20
minutes was ever logged, no matter how many people ran one.

Every request is now logged with `cached: true | false`, and the existing
4 544 rows were back-filled to `false`. This means the 16 months of history is
a floor on real usage, not a measurement, and the undercount is heaviest on
the most common queries. The cache itself is unchanged - hits still skip the
aggregation.

### Only solver runs are logged, never page visits
*2026-08-25*

Nothing is recorded for someone who loads a page and leaves. Logging starts
when a visitor actively runs a query. This is a deliberate line, not an
oversight: opening a page is not consent to being counted.

An earlier attempt at this used Nitro middleware writing a `visits` document
per page render, which was rejected for exactly that reason and removed. The
empty collection was dropped.

Consequences accepted: no funnel (landed versus used) and no bounce rate. No
bot filtering happens at write time either - crawlers do not click Calculate.
`skills/usage_report.py` still filters bot user agents when reading.

The removal also took a pooled Mongo client and a `server/utils/request.ts`
of shared helpers with it. Both existed only to serve the middleware, and
once it was gone `api/words.ts` was their sole consumer, so the endpoint
keeps its own connect-write-close per request as it always had.

### Acquisition is read from the proxy log, not stored by the app
*2026-08-27*

The app briefly captured `document.referrer` on each run into `referer`,
`refererHost` and `source`. That was removed two days later: nginx-proxy-manager
already logs `$http_referer` on every request, so the app was duplicating it.

The proxy is also the better source. On the entry page load it records the true
external referrer. On the `/api/words` POST it records the *current page URL*,
which retains any query string - so a landing tagged `?utm_source=chatgpt.com`
attributes that solver run to ChatGPT with no app code at all. By the time the
app-side field was removed it had captured 0 referrers across 31 runs, while
the proxy log had already attributed 10 runs to ChatGPT that way.

The near-empty field was not a bug. It was verified end to end - a visit
arriving from an external page did store `refererHost: example.com`. Genuine
external referrers are simply rare here: 172 of 49 855 page views, 0.3 %. The
rest is 78.6 % with no referrer (PWA launches, typed URLs, links tapped in
messaging apps, which drop the referrer on hand-off to the browser), plus
scanner traffic that spoofs a referer.

Caveats when reading that log. `binance.com` referrals are fake - 8 datacentre
IPs, exactly 7 hits each, one shared user agent. Count page requests only;
assets inherit the page URL as their referer and multiply every visit by ~10.

Log lives at `/data/logs/proxy-host-3_access.log` in the
`nginx-proxy-manager-app-1` container, host path
`/var/home/core/docker/nginx-proxy-manager/data/logs/`. Retention was raised
from 4 to 52 weekly rotations on 2026-08-27 via a `logrotate-npm.conf`
bind-mounted over `/etc/logrotate.d/nginx-proxy-manager`, because the image
default would discard the history. That mount must not be read-only and needs
SELinux label `container_file_t`: the NPM entrypoint chmods the file, and a
failure there aborts s6 and takes every proxied site down.

The three dead fields were unset from the existing documents.

### Log writes use `event.waitUntil`
*pre-existing, documented 2026-08-25*

A bare detached promise can be dropped by the runtime before it settles.
This previously caused solver logging to silently stop when the write was
moved inside the cached resolver.

### Sitemap `lastmod` is knowingly pinned to deploy time
*2026-08-25*

`sitemap.urls` in `nuxt.config.ts` is a **build-time** source in
`@nuxtjs/sitemap` v8, so `new Date()` there evaluates once per build. The
config comment claiming `cacheMaxAgeSeconds` makes it per-request is wrong -
that option caches the rendered XML.

Left as-is on purpose. Search Console reports the sitemap as Success with
all 3 pages discovered, and both `/` and `/wodl` are recrawled every 1-5
days, so nothing is blocked. Two earlier reports chased "2 warnings, 0 of 3
indexed" figures that come from `sitemaps.list` API fields Google no longer
populates.

If it ever needs to be dynamic, use a runtime `sources: ['/api/__sitemap__/urls']`
endpoint - but derive `lastmod` from the actual theme-rotation timestamp, not
`Date.now()`. A `lastmod` that always says "a second ago" is one Google
learns to discount.

### Piwik Pro and AdSense removed
*2026-08-25*

Neither was ever used - Piwik was never adopted, and the site is not
authorised for AdSense and will not be. Together they loaded ~650 KB of
decoded third-party JS per page view. Cloudflare Web Analytics is the only
remaining third party.

The privacy policy had claimed "we do not log or store these requests" and
"we do not store your game inputs" while `query_logs` recorded every
request. Those claims were removed rather than replaced with a disclosure:
the policy is now silent on server-side logging by owner decision.

### FAQPage schema only where the Q&As are visible on-page
*pre-existing, documented 2026-08-25*

Google's structured-data policy requires FAQPage Q&As to be visible to the
user on the same page. `/wodl` and `/about` carry the schema because both
render the matching sections; `/` deliberately carries none, since its
"What is Binance WODL?" section was removed on 2025-05-24. Schema without
backing content risks rich-result loss or a manual penalty, so do not add it
back to `/` without adding the visible content too.

`/wodl` also declares `HowTo`, which Google frequently promotes into rich
results for "how to ..." queries - the one lever available against that
page's near-zero CTR.

### Footer "Last Updated" date has two sources
*pre-existing, documented 2026-08-25*

`/` and `/wodl` render the live current-week word pool, so they date from
render time. Static informational pages use the build date. Using the build
date everywhere would signal staleness on exactly the two pages whose
content is always current. The value goes through `useState` so SSR and
hydration agree.

### SERP titles: static on `/`, dynamic on `/wodl`
*pre-existing, see `docs/reports/2025-05-24.md`*

The homepage title is theme-agnostic on purpose. Slow-crawl engines (Brave,
Bing) served multi-week-stale snippets when the theme name was in the title.
`/wodl` accepts that trade-off because Google recrawls it roughly daily.
Body content on both pages stays dynamic for freshness.

The title carries both "WODL" and "WOTD": WODL is the community and search
term, WOTD is Binance's official name. Covering both also outflanks the
then-#1 competitor (miguelroquefernandes.com), whose title omits WOTD.

### The solver targets Binance WODL only, not generic Wordle
*pre-existing*

Results are biased toward the current week's theme pool, so a generic Wordle
player would get worse answers. Keywords and schema stay Binance-specific
for the same reason.

### Docker builds on Node 24 so the lockfile's npm major matches dev
*2026-12-04*

A lockfile written by npm 11 fails `npm ci` on npm 10 with "Missing: ...
from lock file" for nested entries npm 11 hoists. This broke deploys twice
(b8c1d0e, c6383a8) while the image was `node:22-slim` (npm 10). The image is
now `node:24-slim` (npm 11), the same major as local dev. If dev moves to a
new npm major, move the image with it.

### `h3` is a direct dependency, pinned to v1
*2026-12-04*

Nitro 2 auto-imports `getQuery` and friends from whichever `h3` sits at the
root of `node_modules`. The eslint config inspector depends on `h3@2`, and
on a fresh lockfile npm hoisted that copy to the root, so every API route
reading the query string threw `Invalid URL`. Declaring `h3@^1` pins the
root copy. Drop the pin only when moving to a Nitro that is built on h3 v2.

### Cloudflare Web Analytics needs an explicit `trigger`
*2026-12-04*

Since `@nuxt/scripts` 1.x, a registry entry with only its config registers
the script without loading it. Without `trigger: 'client'` the beacon
silently stops and Cloudflare shows no traffic. 1.x also serves
`beacon.min.js` from our own origin instead of `static.cloudflareinsights.com`;
the RUM reports still go to `cloudflareinsights.com`.
