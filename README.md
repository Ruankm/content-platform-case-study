# Automated Content Platform

A self-hosted content engine that publishes scheduled articles, deploys itself on a shared Linux server, and reports which content earns attention.

Case study · Next.js · TypeScript · Python · systemd · nginx · Search Console API · GA4 Data API · Telegram MTProto

## The problem

A content business with one engineer needs articles live at the scheduled minute, a server that redeploys unattended, and analytics that support decisions. An hourly CI scheduler published posts hours late. Calendar-window reports compared week-old articles with months-old ones. A community channel needed relevant items without duplicates. The system serves one brand today, and its core does not depend on the niche.

## Architecture

```mermaid
flowchart LR
    subgraph REPO["Git repository"]
        MDX["Articles as MDX, draft flag and publish date"]
        SNAP["Dashboard data snapshots"]
    end
    subgraph VPS["Linux VPS, one memory-capped systemd slice"]
        PUB["Publish timer, every 5 min: undraft due posts, inbound-link gate"]
        DEP["Deploy timer, 2 min after each run: classify change, build, swap release, health check"]
        WEB["Next.js server behind nginx"]
        COL["Collector, 3 times a day or on demand"]
    end
    subgraph DESK["Owner workstation, scheduled tasks"]
        MON["MTProto client: classify, hash dedup, record outcome"]
        OFF["Offer poster: affiliate product search, Bot API"]
        EXP["Local export: invite-link joins, weekly attribution by sub-ID"]
    end
    PUB -->|"commit and push"| MDX
    MDX --> DEP
    SNAP --> DEP
    DEP -->|"release symlink"| WEB
    DEP -->|"new URLs"| IDX["IndexNow"]
    GSC["Search Console and URL Inspection"] --> COL
    GA4["GA4 Data API"] --> COL
    AFF["Affiliate GraphQL API, signed"] --> COL
    SALES["Sales platform API, OAuth client credentials"] --> COL
    EXP -->|"scp"| COL
    COL -->|"commit snapshot"| SNAP
    SRC["Source channels the brand follows"] --> MON
    MON --> DB[("SQLite, WAL")]
    AFF --> OFF
    OFF --> CH["Brand channel"]
```

The community client monitors source channels the brand follows and sorts each message into one of nine types by fixed priority. The brand's own links rank first, so it never loops on itself.

## Engineering decisions

- **Change-aware polling deploy, instead of a build per push.** The collector commits snapshots several times a day, and the server is shared. The deploy script reads the diff: docs-only commits are skipped, data-only commits copy JSON into the live release, everything else builds. A `[deploy]` tag or 12 hours of pending data forces a build.
- **Release directories with an atomic symlink swap.** The script swaps the symlink, restarts the service and polls for HTTP 200 for up to 40 seconds, then rolls back on failure. Static chunks from older builds stay served for 30 days, so open tabs keep working.
- **Scheduling on the server, CI as fallback.** The hourly CI job, kept as a backup, fired every four to nine hours in practice. A systemd timer checks every five minutes. A post publishes only if a published page links to it, because orphan pages were not getting indexed. New URLs go to IndexNow once live.
- **Same-age cohorts.** The collector counts each article's weeks from its publish date and groups articles by publish week, read at four and eight weeks. Forecasts are percentiles of the site's own history, empty without a sample.
- **Sales attributed to the link that sold them.** Checkout links carry a source tag. The collector reads the sales platform's history and commission endpoints with OAuth client credentials and cursor pagination, uses the producer's net value after platform fees, drops refunds and cancellations, and buckets each sale by the local business day instead of UTC. Product sales and affiliate networks then appear side by side for the same period.
- **Experiments with written decision rules.** Each site experiment is a record with a start date, scheduled reading dates, the pages involved and the rule that decides it. A scheduled agent picks the readings that are due, measures only the numbers the rule names, writes a dated verdict and, in its own worktree, ships only small reversible changes: removing or swapping a block, an internal link, or a 301 redirect that retires a post. Anything larger becomes a task for a person.
- **Agents with the least access that works.** A daily decision agent runs on the server as its own Unix user, with no access to the chat token, the code host or sudo. It can only read, and it sees only a numbers-only summary that a script builds from the dashboard. Each run has a spending cap. A fixed post-step, not the agent, delivers its note to one fixed chat, and a failed run triggers an alert unit. If the workstation that normally runs the full agent is off, a reserve mode on the server does the readings only, writes a fixed schema and leaves the result for the workstation to review when it is back.
- **One owner per Telegram session.** An OS lockfile blocks a second client instance after concurrent processes locked the session database. Scheduled posting uses the Bot API for the same reason.

## How it stays up

- A watcher runs every 10 minutes without root. It checks every timer-driven job (failed twice or overdue), the last build result, newly blocked posts, two pages that must answer 200, certificate expiry read from the live connection, and slice memory net of reclaimable cache. The same problem repeats at most once every 3 hours, a "resolved" message follows recovery, and a morning "watcher ok" heartbeat proves the watcher itself is alive. It has 34 tests.
- `flock` guards the deploy, publish and collector jobs. On a push race the publisher retries next cycle and the collector rebases up to three times.
- The slice caps site plus build at 4 GB; the build runs at nice 10 under 3 GB. The web service runs with `NoNewPrivileges` and `ProtectSystem=strict`. A default nginx server rejects unknown hostnames.
- A failed build leaves the live site untouched, and that commit is skipped.
- The client hashes normalized text, author and attachment name, and deduplicates actionable types within 24 hours. Every outcome is stored, including rate-limited messages and failures with their reason. Archives containing executables are rejected.
- Affiliate API calls send the exact signed bytes, since re-serializing the body breaks the SHA-256 signature.
- 63 test files hold more than 1,000 test cases (static count), covering HMAC session signing, the open-redirect guard and cohort math. A content guard runs after every article edit. It reads the 301 table from the site config, so a link to a redirected article is a warning, not an error, and a post can be retired without editing every page that links to it.

## Adapting it to another business

Configuration: monitored channels and destination, API credentials, analytics property, dashboard secrets, articles and frontmatter, the affiliate allowlist module, timer cadences.

Code changes: the domain, server paths and a few IDs are constants, and the classifier rules are niche-specific.

## Known limits

- One server, no CDN. Each code deploy causes two to three seconds of 502 responses.
- A scheduled post goes live about four minutes after its time.
- The health check probes only the home page.
- The community client and two dashboard inputs run on a workstation. When it is off, the dashboard shows the last dated copy.
- Classification is regex only.
- One affiliate network has no API, so its figures come from a manual export.

## Stack

| Layer | Tools |
|---|---|
| Site | Next.js 16 (App Router), React 19, TypeScript 5, Tailwind CSS 4, MDX |
| Server | Ubuntu 24.04, nginx, systemd (services, timers, path units, slices), Let's Encrypt, Bash |
| Analytics collector | Python, Search Console and URL Inspection APIs, GA4 Data API, Shopee Affiliate GraphQL, sales platform REST API (OAuth) |
| Community automation | Python, Pyrofork (Telegram MTProto), Telegram Bot API, SQLite in WAL mode |
| Indexing | IndexNow |
| Tests | node:test with tsx, Python unittest and script tests |
| Development | Solo project |

Source code is private. Happy to walk through it in a call.
