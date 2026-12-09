# analytics

Traffic reporting for **swanpan.io** and **hoyoul.com**, from nginx access logs,
rendered as static HTML by [GoAccess](https://goaccess.io) and served behind
behind **Cloudflare Access** at <https://analytics.limeyeti.com/>.

It exists on its own domain and its own vhost on purpose: a mistake here cannot
break checkout or sign-in on the product sites. Nothing in this repo touches the
application code.

## Why GoAccess

The droplet is 1 vCPU / 2 GB. Plausible, Matomo and Umami all want roughly a
gigabyte before they draw a chart. GoAccess is a single binary that reads log
files, writes HTML and exits — no idle cost, no JS tag, no cookies, no consent
banner. That last point matters: there are children aged 6+ on the platform, so
the less we observe about visitors, the better.

Reports are generated on a timer into static files. `--real-time-html` is
deliberately not used: it holds a websocket server open, which on this box means
a long-lived process sitting on rotated log files.

Cloudflare already offers free traffic analytics — this exists for the history
GoAccess keeps and for country data pulled from nginx's own logs.

## What runs where

| Path | What |
|---|---|
| `/usr/local/bin/swanpan-traffic` | report job (from `bin/`) |
| `/etc/systemd/system/swanpan-traffic.{service,timer}` | oneshot, every 10 min |
| `/usr/local/bin/swanpan-referrals` | referral-URL report job (from `bin/`) |
| `/usr/local/bin/swanpan-referrals-render` | its JSON → HTML renderer |
| `/usr/local/bin/swanpan-index` | rebuilds `/var/www/traffic/index.html` |
| `/etc/systemd/system/swanpan-referrals.{service,timer}` | oneshot, daily 04:17 UTC |
| `/var/lib/swanpan-traffic-referrals/` | **separate** persistence for the above |
| `/etc/nginx/sites-available/analytics.limeyeti.com` | vhost |
| `/etc/nginx/conf.d/{cloudflare-realip,swanpan-logformat,swanpan-cfcountry}.conf` | real IP + log format |
| `/var/www/traffic/` | generated reports (`www-data`, `750`) — incl. `referrals-<site>.html` |
| `/var/lib/swanpan-traffic/<site>/` | GoAccess persistence, one dir per site |
| _(none)_ | no origin password file: Cloudflare Access guards the hostname |

The reports live **outside** the product web roots so a deploy can't wipe them
or sync them back into git.

## Install

```sh
sudo bash install/install.sh
```

Idempotent; safe to re-run. It copies files, creates directories and restarts
nginx. It cannot create the certificate (see **Certificate** below); it checks
for one and refuses to continue if it is missing or does not match the key.

## Certificate

The origin uses a **Cloudflare Origin CA** certificate, not Let's Encrypt.

Origin CA certs are trusted by the Cloudflare edge and by nothing else, which is
exactly the trust model here: the origin answers Cloudflare alone (see **Origin
lock**), so no public CA ever needs to reach this box. That removes the entire
renewal path -- no ACME challenge to serve, no certbot timer, no 90-day cliff to
discover at the worst moment. Validity is 15 years.

The private key never leaves the droplet. Generate it there, hand the CSR to
Cloudflare, and save the returned chain:

```sh
sudo install -d -m 700 /etc/ssl/cloudflare && cd /etc/ssl/cloudflare
sudo openssl req -new -newkey rsa:2048 -nodes \
  -keyout analytics.limeyeti.com.key -out analytics.csr \
  -subj '/CN=analytics.limeyeti.com'
sudo cat analytics.csr     # paste into Cloudflare -> SSL/TLS -> Origin Server
```

Save the certificate as `/etc/ssl/cloudflare/analytics.limeyeti.com.pem`. It
holds **both** blocks Cloudflare returns -- the leaf first, then the
intermediate -- because that file is the full chain nginx serves.

Only list hostnames **this origin** answers in the CSR. A cert for
`analytics.limeyeti.com` is not a license to cover the apex or a wildcard; each
origin gets its own cert with its own names.

Because there is no ACME path, the vhost has no
`.well-known/acme-challenge/` location. If a public cert is ever wanted here
again, that location and its Access exception must come back together.

## Access

The hostname is protected by **Cloudflare Access**, not by the origin.

- Application: *Analytics reports*, self-hosted, `analytics.limeyeti.com`,
  session 168h.
- Policy: *allow* if the email is on the list.
- Identity provider: One-time PIN (the 6-digit code Cloudflare emails), issued
  and rate-limited by Cloudflare.

An unauthenticated request therefore gets a `302` to
`<team>.cloudflareaccess.com/cdn-cgi/access/login/...`. Seeing a `401` with
`WWW-Authenticate: Cloudflare-Access` means the edge did its job but the visitor
was not in the allow-list.

There is deliberately **no** `auth_basic` in the vhost and no password file on
the box. Two overlapping credential stores mean two things to rotate and two
things to misconfigure; the edge is the single place that answers "may this
person in?". `install.sh` reports a leftover `/etc/nginx/.htpasswd-limeyeti`
rather than deleting it, so the operator decides when that credential dies.

This is only sound because of **Origin lock** below: an origin that answers
anyone but Cloudflare makes edge auth decorative.

## Traps worth knowing

Every one of these cost real time. They are not hypothetical.

1. **Cloudflare's `ips-v4` / `ips-v6` have no trailing newline.** Concatenating
   them into a `set_real_ip_from` block produces
   `...2c0f:f248::/32real_ip_header CF-Connecting-IP;` and nginx reports
   `invalid number of arguments in "set_real_ip_from" directive`. Always
   `printf '\n'` between the chunks.
   It also makes a plain `while read` loop skip the last range of each file:
   use `while read -r r || [[ -n $r ]]`. (That bug left `131.0.72.0/22` and
   `2c0f:f248::/32` out of ufw and `real_ip` until 2026-11-29.)

2. **The nginx error line number is where it gave up, not where the fault is.**
   It pointed at line 24 for a file whose real problem was line 3.

3. **`--db-path` is a DIRECTORY.** `goaccess.conf`: "Path where the persisted
   database files are stored on disk". Passing a file gives
   `set_db_path:73 Database path is not a directory`.

4. **GoAccess state files are not namespaced per site.** It writes ~150 files
   with generic names (`II32_REQUESTS_MTRC_HITS.db`, `SI32_DB_PROPS.db`, …).
   Two sites sharing one `--db-path` means the second run overwrites the first's
   history, and `--restore` compounds the damage. One subdirectory per site.

5. **Never `2>/dev/null` a job whose purpose is producing output.** An early
   version ended with `|| echo "render failed"` and exited 0 with an empty
   directory. A green timer that writes nothing is worse than a red one.

6. **`alias` is not `root`.** With `alias`, a location matched by prefix gets
   that prefix *substituted*, so `location = /` with
   `alias /var/www/traffic/index.html` resolves the request `/` to
   `/var/www/traffic/index.htmlindex.html` — a 500. `root` appends the URI
   instead, which is what a directory listing wants.

7. **A config with two `server` blocks cannot be safely regex-edited.** A
   "replace the first `location /`" pass hit the port-80 block instead of the
   :443 one, which would have served reports over plain HTTP with the auth
   directive only in the HTTPS block. `nginx -t` caught it (duplicate location)
   and `set -e` stopped the reload, so nothing went live. Write the whole file.

8. **Verify from outside the box.** Testing `174.138.42.13` from the droplet
   itself goes over loopback, which the firewall permits by design — it returns
   200 whether or not the firewall works. The same goes for `real_ip`: a
   `127.0.0.1` request proves nothing, you must load the site through Cloudflare.

9. **`--hide-referrer` matches the panel value exactly, not a substring.** See
   the Referrer filtering section. A needle that looks obviously right
   (`174.138.42.13`) can hide a 1-hit row and leave a 273-hit row standing,
   because the panel stored the second one with a port.

10. **Use `-o out.json` to inspect reports, not the HTML.** GoAccess's HTML is
    a JavaScript payload: panel metadata and row data live in separate
    structures, `"referring_sites": {…}` describes the columns while the rows
    sit in a later `"data": […]` array, and grepping for a hostname finds
    matches in whichever panel happens to be nearby. Three separate attempts to
    parse that HTML by hand gave three different wrong answers. The JSON output
    has real panels and real arrays:

    ```sh
    goaccess <log> --log-format="$FORMAT" --no-global-config -o /tmp/x.json
    python3 -c 'import json;print(json.load(open("/tmp/x.json"))["referring_sites"]["data"])'
    ```

11. **A green timer and a rewritten report do not mean the filters applied.**
    Both were true while self-referrals were still visible. Check the content of
    the panel you changed, in the format the tool stores it.

## Referral URLs (full path, not just the host)

Two GoAccess panels, and they are not the same thing:

| Panel | Shows | Default |
|---|---|---|
| `REFERRING_SITES` | host only — `google.com` | enabled |
| `REFERRERS` | **full URL** — `google.com/search?q=...` | **disabled** |

The shipped `/etc/goaccess/goaccess.conf` contains `ignore-panel REFERRERS`
(line 534). That is why the main reports only ever show hosts: the full-URL
data is parsed and then thrown away. Our `log_format` already records
`"$http_referer"`, so nothing needs re-logging — only re-displaying.

`swanpan-referrals` produces `referrals-swanpan.html` and
`referrals-hoyoul.html` alongside the main reports, served from the same
basic-auth vhost.

### Why the self-referral filter is Python, not `--hide-referrer`

`--hide-referrer` is an **exact match** on the stored value. The `REFERRERS`
panel stores the **full URL including the path**, so the set of values to hide
is unbounded — `https://www.swanpan.io/store`, `/learn`, `/learn/1-2`, and every
other path the site can build. No fixed needle list covers that, and wildcards
are documented for `--ignore-referrer` but **not** for `--hide-referrer`.

So `swanpan-referrals` asks GoAccess for unfiltered JSON and filters **by host**
in `swanpan-referrals-render`. That is the rule we actually want: drop referers
whose host is one of ours. Empirically, a bare `https://www.swanpan.io` needle
hides **0** of the 265 path-bearing rows; only exact full-URL forms match, and
those change every time a new route ships.

The report keeps four buckets rather than one flat list:

- **External referral URLs** — the useful one
- **External referring hosts** — deduped by host
- **Self-referrals** — internal navigation, kept visible but labelled
- **No referer** — the count of hits with no `Referer` header at all

That last bucket matters more than it looks. A share near zero on a site with
real traffic means most hits are logged-in navigation, not new arrivals.

### Schedule: daily at 04:17 UTC, and why not midnight

**Known gap.** nginx logs rotate when `logrotate.timer` fires
(`OnCalendar=daily`, about **00:00 UTC**), not at ~23:55 as this section used
to say. The live `*.log` is renamed to `*.log.1` and starts over. This job
reads only the live `*.log`, so a 04:17 run sees only 00:00–04:17; everything
from 04:17 to 24:00 rotates into `*.log.1` before the next run and is never
counted. The fix is to read `*.log.1` too. See `docs/ops/README.md` §5.

Midnight UT is deliberately avoided. It is minutes from rotation, so clock skew
or a slow logrotate would skip a whole day silently. `Persistent=true` re-fires
a missed run after downtime.

### Separate state dir, on purpose

`/var/lib/swanpan-traffic-referrals/`, not `/var/lib/swanpan-traffic/`. The main
job's state was seeded under different flags, and `--persist`/`--restore`
replays already-ingested rows — sharing it would resurrect rows this report
exists to exclude. The two jobs cannot poison each other.

### Referer values are attacker-controlled

Real garbage in our logs: `https://google.com, http://www.hoyoul.com/photos/...`
— two URLs stuffed into one header. The renderer splits on the comma and
classifies by the **last** URL, then buckets anything that will not parse as a
URL into **Unparseable referers** rather than dropping it silently.

## Referrer filtering

Two flags that are easy to mix up:

- `--hide-referrer=<needle>` hides the source from the REFERRING SITES panel but
  **still counts the visit**. Use for self-referrals: the visit is real, it just
  isn't an acquisition.
- `--ignore-referrer=<needle>` drops the hit entirely. Use for spam referrers
  that inflate totals.

### The needle must equal the panel value EXACTLY

This is trap 9 and it cost hours. `--hide-referrer` does **not** substring-match.
It compares against the value GoAccess stores in the referring-sites row, and
that value is the **host, with the port if one was present** — not the URL.

Measured on one log, counting the rows left afterwards:

| needle | drops | leaves behind |
|---|---|---|
| `174.138.42.13` | `174.138.42.13` (1 hit) | **`174.138.42.13:443` (273 hits)** |
| `174.138.42.13:443` | `174.138.42.13:443` | `174.138.42.13` |
| `*174.138.42.13*` | nothing | everything |
| `http://www.hoyoul.com` | nothing | everything |
| `www.hoyoul.com` | `www.hoyoul.com` | — |

So the needle list has to spell out every literal form the panel can hold.
`hoyoul.com` and `www.hoyoul.com` are two rows, and hiding one leaves the other.
The same referrer seen with and without a port is two rows.

Wildcards do not help — a `*needle*` pattern matched nothing. Scheme-prefixed
needles (`http://…`) also match nothing, because the panel never stores the
scheme.

### Changing the needle list needs a state reseed

`--hide-referrer` filters at **ingest**. `--persist`/`--restore` replays rows
that are already in the database, and those rows were ingested under whatever
flags existed at the time. A row that got in before the needle did stays in
every subsequent report forever.

Symptom: you edit the flags, the timer goes green, the report is rewritten
(bytes change), and the offending row is still there. Nothing is broken — the
row is being restored, not re-parsed.

Reseed after any filter change:

```sh
systemctl stop swanpan-traffic.timer
mv /var/lib/swanpan-traffic /var/lib/swanpan-traffic.bak-$(date +%s)
install -d -o www-data -g www-data /var/lib/swanpan-traffic
systemctl start swanpan-traffic.timer
```

Use `mv`, not `rm`, and **do not run the job by hand immediately afterwards**.
Let the timer produce the report, and make any verification wait for a report
whose mtime is newer than the reseed — checking "is the file recent?" against
the clock happily passes on the run you just did manually, which is how a stale
report gets mistaken for a fixed one.

Cost of a reseed is small: the job reads only the current `*.access.log`, not the
rotated `.1`/`.2.gz` files, so history beyond the current file was never in the
report to begin with.

Currently hidden:

- swanpan: `swanpan.io`, `www.swanpan.io`, `174.138.42.13`, `174.138.42.13:443`
- hoyoul: `hoyoul.com`, `www.hoyoul.com`, `calebkang.com`, `www.calebkang.com`,
  `174.138.42.13`, `174.138.42.13:443`

The droplet's own IP appears as a **referrer** (not just a client), because hits
to `https://174.138.42.13/` produce redirects that carry it as the source.
`--exclude-ip` cannot touch that — it filters the client column. It needs a
`--hide-referrer` needle like any other referrer.

## Origin lock

`hoyoul.com` ran for a long time with DNS-only records — all four hostnames
resolved straight to the droplet, so there was no WAF, no bot rules and no rate
limiting in front of it. One Google Cloud address was responsible for 190 of the
last 200 requests, probing `/dashboard`, `/settings` and `/api/auth` (all 405).

Proxying the records helps only clients that resolve through DNS. Anything
holding the origin IP goes straight past Cloudflare. The fix is a packet filter:
allow 80/443 only from Cloudflare's published ranges, keep SSH open so the box
can't be locked out, and arm a rollback timer in case the rule set is wrong.

No script maintains these rules: they were added by hand, following
`hkang1/droplets` → `runbooks/rebuild-websites-droplet.md`, and must be updated by
hand when Cloudflare changes its ranges. See `docs/ops/README.md` §2.

## Reading the reports

Two caveats, both temporary:

- **Country panels** are only meaningful once a day or two of post-`real_ip`
  traffic has accumulated. Older lines have no `CF-IPCountry` header.
- **Before proxying**, `hoyoul.html` was mostly one bot. Ignore historical
  spikes there; they are not visitors.
