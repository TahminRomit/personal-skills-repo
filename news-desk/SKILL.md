---
name: news-desk
description: >
  Produce a rolling news brief of roughly the last 24 hours across Bangladesh and
  the world — politics, geopolitics, breaking news, economy and business, campus
  and education — with Ground News-style coverage maps: which outlets ran each
  story, their known lean, blindspots, and framing differences. Trigger whenever
  the user asks for news or a rundown: "gimme news", "what's happening", "catch me
  up", "brief me", "anything I should know", "news of the last 24 hours", "what's
  new since yesterday", or Bangla equivalents ("আজকের খবর", "কী হচ্ছে", "ব্রিফিং").
  Use it even when no source is named. Not for summarising one pasted article or a
  single feed, and not for sports or showbiz roundups.
---

# News Desk

One pass that replaces reading five newspapers. Optimise for **what changed, who
says so, and how they differ** — not for completeness.

## Contract

- **Window:** rolling 24 hours, Asia/Dhaka (UTC+6). Stamp the brief: `as of Tue
  10 Nov 2026, 18:45 BST`.
- **Length (user override):** 15 Bangladesh items + 15 world items, minimum 10
  per section. Top 5 first, then by desk. Each item 2–4 sentences, hard cap 90
  words. The two sections are the primary structure; keep the older desk
  headings as sub-groups inside them where useful.
- **Never invent** a story, source, number, quote, or lean. Single-source stories
  are labelled as such.
- **Verify and link:** every item carries one primary source link; links from
  Google News are marked `via Google News`. Cross-check the top 5 leads with
  targeted `websearch` (Exa) queries. Batch the five leads into one search call
  when the tool supports it. Start with one query per lead; make a second search
  only to resolve a material conflict, verify a consequential number, or check
  a disputed claim. Do not perform routine multi-query research on every item.
- **Delta:** each of the top 5 carries a `New since last brief:` line computed
  against the most recent archived brief in `news/`. After publishing, save the
  brief to `news/YYYY-MM-DD-brief.md` automatically.
- **Noise control:** drop sports, showbiz, lifestyle and single-incident crime
  unless it passes the significance test below — apply it to the Bangladesh
  section too. Mark items useful for study/current affairs with 📚 (economics,
  business, trade, labour, energy, policy, central banks).
- **Excluded by default:** sports, showbiz, celebrity, lifestyle, recipes, routine
  market wraps, crime blotter. Exception only if it passes the significance test
  (below).

## Step 1 — Collect

Use Code Mode `execute` with `fetch` (no shell, no files). Fetch every feed in
parallel with `Promise.allSettled`, ~15s timeout each. Parse RSS `<item>` and
Atom `<entry>`; strip HTML from titles and descriptions; keep title, link,
pubDate, description (trim to 300 chars), outlet name, source link, and
`<category>` where the feed provides it.

Filter to the window with a **±2 hour grace** (feeds mislabel timezones). Drop
items with no parseable date unless the outlet is a wire service.
Fetch the registered feeds once, in parallel. Do not repeatedly refetch
working feeds, open every article, or search every headline individually. The
feed collection is the broad discovery pass; web search is reserved for the
five leads and exceptional claims.

**Noise filter before clustering:** drop items whose category or headline is
sports, showbiz, celebrity, lifestyle, recipes, scores, or a routine single
arrest/fire with no wider pattern. A wave of arson or a mass-casualty event
passes; one bus fire or one celebrity story does not. Keep the dropped count
to report in the Feeds line.

**Fallback order when a feed fails:** (1) alternate URL from the registry, (2)
Google News site search —
`https://news.google.com/rss/search?q=site:DOMAIN&hl=bn&gl=BD&ceid=BD:bn`
(use `hl=en-US&gl=US&ceid=US:en` for English outlets in other countries), (3)
skip it and disclose. Never drop a dead feed silently.

For discovery — finding new outlets or filling a genuinely thin section — use
`websearch` (Exa-backed) only when the existing feed pool is insufficient.
Verify a candidate by fetching its feed and confirming a fresh item before
adding it to the registry. Do not search for new sources on every routine run.

### Registry (verified 18 Nov 2026)

**Bangladesh — direct RSS**

| Outlet | URL | Note |
|---|---|---|
| The Daily Star | `https://www.thedailystar.net/news/rss.xml` | Working. **Do not use** `/frontpage/rss.xml` — frozen at Jul 2022 |
| The Daily Star — Bangladesh | `https://www.thedailystar.net/news/bangladesh/rss.xml` | Added 18 Nov: 10 items, good for local depth |
| The Daily Star — World | `https://www.thedailystar.net/news/world/rss.xml` | Added 18 Nov: 10 items, BD angle on world news |
| Prothom Alo | `https://www.prothomalo.com/feed/` | ~100 items, Bengali |
| Jago News 24 | `https://www.jagonews24.com/rss/rss.xml` | ~100 items, Bengali. Titles are CDATA-wrapped — fixed by the `strip` above |
| bd24Live | `https://www.bd24live.com/feed` | English, 10 items |
| bdnews24 | `https://bdnews24.com/?widgetName=rssfeed&widgetId=1150&getXmlFeed=true` | Returns an HTML page, not RSS — scrape headline anchors |

**Bangladesh — blocked / dead (always use Google News fallback)**

| Outlet | Why |
|---|---|
| Kaler Kantho | 403 to all RSS paths |
| Jugantor | Cloudflare challenge |
| Banglanews24 | Cloudflare challenge |
| TBS (`tbsnews.net`) | `/feed` 404 as of 18 Nov; `/rss.xml` frozen 2021 |
| Financial Express | `/rss` 404 as of 18 Nov |
| Daily Sun | `/rss` 403 |
| Bangladesh Pratidin | `/rss` 403 |
| Dhaka Tribune | `/rss` 404 |
| UNB | `/rss` 404 |
| BSS | `/rss` returns 200 but zero items |
| Bangladesh Post | `/feed` 404 |
| New Age, Ittefaq, Samakal, Bonik Barta, RisingBD | previously dead — do not retry |

For any of the above, use
`https://news.google.com/rss/search?q=site:DOMAIN&hl=bn&gl=BD&ceid=BD:bn`.
This was verified working on 18 Nov for Kaler Kantho, Jugantor, Banglanews24,
Jago News 24 and bdnews24. Always label these items "via Google News".

**International — direct RSS**

| Outlet | URL | Lean tag |
|---|---|---|
| BBC World | `https://feeds.bbci.co.uk/news/world/rss.xml` | centre |
| Al Jazeera | `https://www.aljazeera.com/xml/rss/all.xml` | centre-left, Qatari state-funded |
| The Guardian World | `https://www.theguardian.com/world/rss` | centre-left |
| NYT World | `https://rss.nytimes.com/services/xml/rss/nyt/World.xml` | centre-left |
| Washington Post World | `https://feeds.washingtonpost.com/rss/world` | centre-left |
| FT World | `https://www.ft.com/world?format=rss` | centre, business-liberal |
| France 24 | `https://www.france24.com/en/rss` | centre, French public |
| NPR World | `https://www.npr.org/rss/rss.php?id=1004` | centre-left, US public |
| Foreign Policy | `https://foreignpolicy.com/feed/` | centre, analysis-heavy |
| The Diplomat | `https://thediplomat.com/feed/` | centre, Asia-Pacific; often undated — context only |
| SCMP | `https://www.scmp.com/rss/91/feed` | centre, Alibaba-owned, China perspective |
| Times of India | `https://timesofindia.indiatimes.com/rssfeedstopstories.cms` | centre-right, Indian; CDATA — fixed by `strip` |
| The Hindu | `https://www.thehindu.com/news/international/feeder/default.rss` | centre-left, Indian; CDATA — fixed by `strip` |
| The Economist | `https://www.economist.com/international/rss.xml` | centre, weekly — analysis, not breaking; CDATA — fixed by `strip` |
| The Independent | `https://www.independent.co.uk/news/world/rss` | centre-left, UK — added 18 Nov |
| Japan Times | `https://www.japantimes.co.jp/feed/` | centre, Japanese — added 18 Nov |
| Indian Express | `https://indianexpress.com/section/world/feed/` | centre, Indian — added 18 Nov |
| CNBC | `https://www.cnbc.com/id/100727362/device/rss/rss.html` | centre-right, US business — added 18 Nov |
| TASS | `https://tass.com/rss/v2.xml` | state-affiliated, Russian — added 18 Nov, label as such |

**International — verified replacements for dead/blocked feeds (18 Nov 2026)**

| Wanted outlet | Use instead | Newest item | Note |
|---|---|---|---|
| CNN | `https://news.google.com/rss/search?q=site:cnn.com&hl=en-US&gl=US&ceid=US:en` | ~3h | CNN's own feeds froze in 2023/24 — do not use `rss.cnn.com` |
| DW | `https://rss.dw.com/rdf/rss-en-all` | ~0h | **Was never dead** — RDF `<item rdf:about>` needed the regex fix below. Atom variant also works |
| NDTV | `https://feeds.feedburner.com/NDTV-LatestNews` | ~0h | `ndtv.com/*/feed` returns 403; Google News `site:ndtv.com` also works (~2h) |
| CNA | `https://www.channelnewsasia.com/api/v1/rss-outbound-feed?_format=xml` | ~1h | `/rss.xml` is 404; category params return zero items — use the plain endpoint |
| Al Arabiya | `https://news.google.com/rss/search?q=site:alarabiya.net&hl=en-US&gl=US&ceid=US:en` | ~10h | All direct paths 403 |
| Anadolu | `https://news.google.com/rss/search?q=site:aa.com.tr&hl=en-US&gl=US&ceid=US:en` | ~4h | Direct `/en/rss` resets the connection over http and https |
| Dawn | `https://news.google.com/rss/search?q=site:dawn.com&hl=en-US&gl=US&ceid=US:en` | ~2h | All direct paths 403/404 |
| The National | `https://news.google.com/rss/search?q=site:thenationalnews.com&hl=en-US&gl=US&ceid=US:en` | ~2h | All direct paths 404 |

**Popular international — extra working feeds (verified 18 Nov 2026)**

| Outlet | URL | Lean tag |
|---|---|---|
| ABC News (US) | `https://feeds.abcnews.com/abcnews/topstories` | centre-left, US |
| CBS News | `https://www.cbsnews.com/latest/rss/main` | centre, US |
| Fox News | `https://feeds.foxnews.com/foxnews/latest` | right, US |
| TIME | `https://time.com/feed/` | centre, US |
| CBC | `https://www.cbc.ca/webfeed/rss/rss-topstories` | centre-left, Canadian public |
| ABC News (Australia) | `https://www.abc.net.au/news/feed/51120/rss.xml` | centre-left, Australian public |

**Still unusable — do not retry:** Xinhua (frozen 2018), NBC direct `/feeds/rss` (404 — use Google News `site:nbcnews.com`), Politico (403), UPI (403), Sky News (404), Hindustan Times (404), India Today (frozen 2009), TRT World and A News Turkey (404), The News International and Express Tribune (403/404), Khaleej Times and Gulf News (404).

Reuters, AP, AFP and Bloomberg have no dependable free RSS. Reach them through
Google News queries (`hl=en-US&gl=US&ceid=US:en`), or cite them only when a
fetched outlet is quoting them. These are `wire` tag and should count as one
cluster when several outlets carry the same wire copy.

### Collector skeleton

```js
const FEEDS = [["Prothom Alo","https://www.prothomalo.com/feed/"], /* ... */];
const HOURS = 24;
// CDATA first: many feeds wrap titles as <![CDATA[text]]>, and a naive tag
// strip removes the whole wrapper including the text.
const strip = s => s.replace(/<!\[CDATA\[/g,"").replace(/\]\]>/g,"")
  .replace(/<[^>]+>/g," ").replace(/&[a-z]+;/g," ")
  .replace(/&#\d+;/g," ").replace(/\s+/g," ").trim();
const cut = (s,n) => s.slice(0,n);

const res = await Promise.allSettled(FEEDS.map(async ([name,url]) => {
  const r = await fetch(url, { headers: { "User-Agent": "Mozilla/5.0", "Accept": "application/rss+xml, application/xml, text/xml, */*" } });
  const t = await r.text();
  // \b[^>]* matters: RDF feeds use <item rdf:about="...">, which a bare
  // <item> regex silently misses (that's why DW looked dead).
  const blocks = [...t.matchAll(/<(?:item|entry)\b[^>]*>([\s\S]*?)<\/(?:item|entry)>/g)];
  return blocks.map(b => {
    const x = b[1];
    const g = re => (x.match(re)||[])[1]||"";
    const d = new Date(strip(g(/<(?:pubDate|published|updated)>([\s\S]*?)<\//)));
    return { outlet: name, title: strip(g(/<title[^>]*>([\s\S]*?)<\/title>/)),
      link: strip(g(/<link[^>]*>([\s\S]*?)<\/link>/)) || strip(g(/<link[^>]*href="([^"]+)"/)),
      date: isNaN(d) ? null : d.toISOString(),
      desc: cut(strip(g(/<(?:description|summary)>([\s\S]*?)<\//)), 300) };
  }).filter(i => i.title && (!i.date || Date.now()-new Date(i.date) < (HOURS+2)*36e5));
}));
return res.map(r => r.status==="fulfilled" ? r.value : []);
```

## Step 2 — Cluster

One event = one item, even when ten outlets rewrite the same wire copy.

- Same actor + same action + same development → one story. Keep the most
  specific headline, note the spread.
- Separate **event** from **reaction**. A reaction becomes its own item only if it
  changes something: a resignation, an ultimatum, a policy, a charge.
- Eight outlets carrying one ministry statement is **one** story. Say
  "wires carrying a single statement" rather than implying independent reporting.
- Incremental death tolls with no new development merge into one line.

## Step 3 — Select

Score each cluster: **impact × coverage breadth × recency** (1–3 each).
Use Bangladesh relevance as a tie-breaker, not as a reason to promote a minor
story above a materially more consequential one.

- Impact 3: changes policy, security, prices, or affects >1 million people.
- Impact 2: significant institutional, economic or political consequence.
- Impact 1: notable but contained.

Take the top 5 overall for the 60-second version, then fill **15 Bangladesh** and
**15 world** items by score. Drop press releases, routine arrests, daily market
recaps, and anything whose only new element is a number. If the local pool cannot
reach 15 without padding, say so explicitly rather than inventing or recycling.

**Significance test for sports/showbiz/crime** — include only if it involves death
or disaster, a national scandal, a legal or policy change, >$100m, an
international incident, or a repeated pattern affecting a sector (e.g. a wave
of branch arsons). A World Cup final qualifies; a celebrity breakup or one
stolen car does not.

## Step 3b — Exa cross-check (top 5 only)

Run one targeted `websearch` (Exa-backed) query per lead story, preferably
batching all five in one tool call. Verify the central event, key number and
attribution against the collected reports and search results. Add a second
query only when the first reveals a material conflict, a consequential
unverified number, a disputed claim, or a serious single-source risk. If a claim
remains supported by only one party or outlet, label it `claim` or keep it out
of the top 5. Do not browse every article page or cross-check all 30 items.
The aim is to resolve material uncertainty, not to accumulate citations.

## Step 4 — Coverage and lean map

Use the collected feed items to count **distinct outlets** for each story; do
not launch a separate search just to build a coverage count. Split the count
into **original** and **wire/rewrite** only when the feed description, byline,
syndication label or matching copy makes that distinction reasonably clear.
Wire services (Reuters, AP, AFP, Bloomberg) and near-identical rewrites count
as `wire/rewrite`; demonstrably original reporting counts as `original`. If the
origin is unclear, give the outlet count and mark the split `unclear` rather
than investigating every article. Never present 17 rewrites as 17 independent
reports.

**Bangladesh tags** (do not import US left/right — it does not map):

| Tag | Meaning |
|---|---|
| `gov-aligned` | Historically or reportedly close to the party in power, or owned by a politically connected house |
| `opposition-leaning` | Consistent editorial sympathy with the opposition |
| `business-liberal` | Market-friendly, English-language business press |
| `independent/centre` | No consistent partisan line; wire-like |
| `state` | BSS, BTV, national broadcaster |

Working defaults: Prothom Alo, Daily Star, bdnews24, Jago → `independent/centre`;
TBS, FT-style business desks → `business-liberal`; Kaler Kantho, Jugantor,
Banglanews24 → tag by ownership and current line, and mark `contested` if the
outlet's position has shifted recently. When unsure, write `unrated` — never guess.

**International tags:** `left`, `centre-left`, `centre`, `centre-right`, `right`,
`wire`, `state-affiliated` (Xinhua, RT, Press TV, Al Arabiya, SCMP with caveat).

Format the line compactly:

> `Coverage: 7 — 3 original, 4 wire/rewrite — 4 centre, 2 centre-left, 1 state (Al Jazeera)`

**Blindspot:** ≥3 outlets on one side of a story and 0 on the other. In
Bangladesh terms: covered only by gov-aligned outlets, or only by
opposition-leaning ones.

**Framing delta (max 2 clauses, concrete):**
- "AL-leaning outlets lead with the arson; independent outlets lead with the
  crackdown."
- "Indian outlets frame it as Pakistan-backed; Al Jazeera leads with civilian
  casualties."
- "Business press focuses on the subsidy cost; Bengali press on the queues."

**Honesty rules:** a lean tag describes ownership and editorial tendency, not
factuality, and never a single article. A `centre` tag does not mean unbiased.
State this once, in one line, at the end — do not repeat the caveat per item.

## Step 5 — Write

```
# News brief — Thu 19 Nov 2026, 00:40 BST
*Last 24 hours · 30 items (15 Bangladesh + 15 world) · X feeds · Exa-checked top 5*

## ⚡ The 60-second version
1. **Headline** — one line, max 25 words. `New since last brief:` one short line
   naming what actually changed.
...5 items

## 🇧🇩 Bangladesh (15 items)
📚 **[Headline]** — 2–4 sentences: what happened, then why it matters (mechanism or
consequence, not "this is important"). Prefix 📚 only when it has study/current-
affairs value (economics, trade, labour, energy, policy, central banks).
`Link:` source URL (mark `via Google News` for aggregator links) · `Coverage:` N
— X original, Y wire/rewrite — lean mix · `Status:` confirmed / single-source /
developing / claim · `📚` where relevant
`Framing:` one line, only when there is a real divergence.

Use sub-headings inside the section as needed: politics and governance; labour,
fire and public order; economy and infrastructure; campus and education (DU first,
then national); weather. A short "Also developing — Bangladesh" one-liner list is
allowed on top of the 15.

## 🌍 World (15 items)
Same item format. Sub-headings: geopolitics and security; economy, technology,
health and law. A short "Also developing — world" one-liner list is allowed on
top of the 15.

## 🕳 Blindspots
Stories with lopsided coverage, one line each. Note any section that stayed
domestic-only or single-source.
## 📌 What to watch in the next 24 hours
3 bullets, each with a concrete trigger ("if the bank licence is cancelled…").
## 🧾 Feeds
One line: pulled X, blocked Y (used Google News), stale Z, dropped N as noise.
```

Rules for the prose:

- Lead with the actor and the verb. No "in a significant development", no "amid",
  no "landscape", no "underscores".
- "Why it matters" must name a consequence: prices, votes, cases, troops,
  liquidity, enrolments.
- Attribute contested claims: "police say", "the ministry claims", "the opposition
  alleges". Use a range for disputed tolls.
- Numbers exact when known, "about" when not. Taka first, USD in brackets for
  large figures.
- Keep transliterations consistent across the brief (one spelling of a name).
- No link dump: one primary link per item at most.

## Modes

| User says | Do |
|---|---|
| "gimme news" / default | 24h brief above |
| "what's new since yesterday" | If a brief exists in this conversation, cover only what changed since it; otherwise 24h |
| "just headlines" | Numbered list, ≤12 words each, no coverage lines, no framing |
| "deep dive on X" | One story, 400–600 words, 6+ outlets, full framing comparison, timeline |
| "save it" | Save the current brief to `news/YYYY-MM-DD-brief.md` if it was not already archived |
| archive (default) | Every published brief is saved to `news/YYYY-MM-DD-brief.md` without asking; the user approved this for the delta feature. Read the most recent archive for `New since last brief:` lines |

## Failure handling

- **Fewer than 6 items in 24h:** widen to 36h and say so.
- **One story dominating:** cap it at 3 items, roll the rest into "also developing".
- **Conflicting tolls or claims:** give the range, attribute each figure.
- **No web access:** say so and stop. Do not fall back on memory — stale "news" is
  worse than none.
- **Feeds stale:** if a feed's newest item is older than 48h, treat it as dead and
  switch to the Google News fallback rather than reporting old news as current.
