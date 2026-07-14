# Sherlocks.AI Competitor Intelligence — Weekly Run Spec

This repo is the source of truth for competitor analysis on Sherlocks.AI (AI SRE / AI
root-cause-analysis / AI incident management space). A Claude instance runs this spec
**once per week**, on any machine, with only this repo checked out and web search/fetch
available. Follow it exactly so results are consistent run to run.

## Ground rules

- Every write is either an **update-in-place** on a current-state file or an **append** to
  a log file. Never delete history from a log file. Never silently overwrite a snapshot
  field without recording what changed (see Run Summary below).
- Every fact you add needs a `source_url` (or `url` column) and a date. No unsourced claims.
- Dedupe before appending: for changelog/news/funding history, check whether an equivalent
  row already exists (same competitor + same title/headline/round, roughly same date)
  before adding a new one.
- If you cannot verify something confidently, leave the field blank rather than guessing.
  A blank is honest; a wrong guess pollutes every future run that reads it.

## Files

| File | Type | Purpose |
|---|---|---|
| `data/competitors.csv` | current-state snapshot, update in place | One row per competitor: threat level, keywords they bid on, funding stage, total raised, last round, lead investors, valuation, domain. |
| `data/keywords_sem.csv` | current-state snapshot, update in place | Keyword → which competitors are running paid ads on it (SEM competitive tracking). |
| `data/gtm_strategy.csv` | current-state snapshot, update in place | Per competitor: positioning, target segment, pricing model, GTM channels, key partnerships. |
| `data/funding_history.csv` | append-only log | One row per funding round ever observed, per competitor. Never edit past rows. |
| `data/changelog.csv` | append-only log | One row per new feature, blog post, event, or logo/customer spotted on a competitor's site. |
| `data/news_monitor.csv` | append-only log | One row per relevant news item matching monitored terms. |
| `data/seo_performance.csv` | append-only log (weekly snapshot rows) | How Sherlocks.AI's own content is performing in search each week. |
| `runs/<YYYY-MM-DD>/summary.md` | new file per run | Human-readable digest of everything that changed this run. |

## Weekly procedure

### 0. Bootstrap (only if missing)
For any competitor in `competitors.csv` with a blank `domain`, resolve their official
website (via their Crunchbase `source_url` or a web search for "`<name>` official
website"). Verify it's actually them before filling it in. This only needs to happen once
per competitor.

### 1. Funding refresh
For each competitor, web search for `"<name>" funding OR raises OR Series` news from the
last ~30 days (Crunchbase, TechCrunch, company blog, press release).
- If a new round is found: append a row to `funding_history.csv`, then update the
  matching fields (`funding_stage`, `total_raised_m`, `last_amount_raised`,
  `last_round_date`, `lead_investors`, `source_url`, `last_verified`) in `competitors.csv`.
- If nothing new: just bump `last_verified` to today's date in `competitors.csv`.
- Note every funding change in the run summary.

### 2. Feature / content / customer tracking
For each competitor's domain, check their **blog**, **changelog/release notes**,
**events/webinars page**, and **customers/case-studies page** (try `<domain>/blog`,
`/changelog`, `/customers`, `/case-studies`, `/events`, or search
`site:<domain> blog OR customers OR changelog`).
- Compare against the most recent `changelog.csv` entries for that competitor.
- For anything new (a blog post, a shipped feature, a new named customer/logo, an
  event/webinar), append one row to `changelog.csv` with `type` set to
  `feature` / `blog` / `event` / `customer` and a one-line `summary`.
- Don't append things you've already logged in a prior run.

### 3. GTM strategy check
Skim each competitor's homepage, pricing page, and About/careers page. Update
`gtm_strategy.csv` in place only when something has materially changed (new pricing
tier, new stated target segment, new named partnership) — this file changes rarely,
so most weeks most rows stay untouched.

### 4. News monitoring
Web search each of these terms (and close variants) restricted to roughly the last 7
days: **"AI SRE"**, **"AI root cause analysis"**, **"AI incident management"**,
**"autonomous incident response"**, **"AIOps"**. Also check for Sherlocks.AI's named
competitors specifically in the news.
- For each genuinely relevant hit (funding, product launch, partnership, industry
  commentary — not noise), append a row to `news_monitor.csv`: date, which term matched,
  headline, source, url, and a 1–2 sentence summary of what it says.
- Skip duplicates of stories already logged.

### 5. Sherlocks.AI search performance
Web search Sherlocks.AI's own target keywords/topics (pull from `keywords_sem.csv`
categories, e.g. "AI SRE platform", "reduce MTTR", "AI root cause analysis") and see:
- Does Sherlocks.AI content appear on page 1? For which queries?
- Which specific Sherlocks.AI blog/page is showing up, and roughly where?
- What competitor content is outranking it, if any?
Append one row per notable query to `seo_performance.csv` each week, so this builds into
a trend over time.

### 6. Keyword/SEM refresh
Spot-check whether the same competitors are still bidding on the tracked keywords in
`keywords_sem.csv` (search the keyword, note sponsored results). Update the
`companies_bidding` and `last_checked` columns in place.

### 7. Write the run summary
Create `runs/<YYYY-MM-DD>/summary.md` (use today's date) covering, in this order:
funding changes, new features/content/customers by competitor, GTM changes, news
monitor hits, and search performance notes. Keep it skimmable — bullets, not prose.

### 8. Commit
Commit everything changed this run with message:
`Weekly competitor intel update - <YYYY-MM-DD>`

## Adding a new competitor later
Add a row to `competitors.csv` and `gtm_strategy.csv` with the new name, resolve its
domain (step 0), and it's automatically in scope for every subsequent step.
