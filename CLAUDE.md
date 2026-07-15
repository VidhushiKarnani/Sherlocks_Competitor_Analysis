# Sherlocks.ai Competitor Intelligence — Instructions for Claude

This file is read automatically by Claude Code every time someone opens a
terminal in this folder and starts Claude. It is the reason this system works
on any machine, for any teammate, with zero setup: the instructions travel
with the repo, not with a particular computer or person.

## Who we are

Sherlocks.ai — AI-powered Site Reliability Engineering (SRE) incident
management. Brings AI "SRE teammates" into a company's Slack that
autonomously investigate alerts, run root-cause analysis, and help resolve
incidents. Founded 2025 (Gaurav Toshniwal, Akshat Jain). Pre-seed raised
(~$0.9M / ₹7.5cr, led by SenseAI Ventures, with Upekkha). Deploys inside the
customer's own VPC. Full baseline profile: `company/sherlocks-ai.md`.

## Folder structure

```
competitors.yaml           <- master competitor list, grouped by tier
company/sherlocks-ai.md    <- our own profile, for comparison
competitors/tier-1/        <- closest AI-native rivals, deep weekly research
competitors/tier-2/        <- large incumbents bolting AI onto existing
                               products, lighter weekly check
competitors/tier-3/        <- adjacent/unclear-fit companies, watch only
reports/YYYY-MM-DD.md      <- one dated report per run, never overwritten
ads-keywords.json          <- keyword + location list for the paid-search check
scripts/check_ad_keywords.py <- runs the paid-search/sponsorship check (SerpApi)
data/ads-intelligence/     <- dated summaries + raw JSON from that check
.env                       <- local-only secrets (SERPAPI_KEY). Never committed.
.claude/commands/          <- shortcut commands (see below)
```

Git history on the `competitors/*.md` files IS the change log — every time a
file is updated and committed, `git log -p <file>` shows exactly what
changed and when. Don't build a separate changelog file.

## When asked to run a weekly update (or when `/update-report` is invoked)

Work through this checklist in order:

1. **Read `competitors.yaml`** to get the current tier list. If the person
   running this says a company should be added, removed, or re-tiered,
   update that file first.

2. **For every Tier 1 company**, web-search for changes since the
   `Last updated` date in its profile file, specifically:
   - Pricing & packaging changes
   - New product launches / roadmap announcements
   - Funding rounds, acquisitions, leadership changes
   - Marketing/positioning shifts, notable campaigns
   - Anything discoverable about paid ads / sponsored keywords / SEO moves
     (note plainly if this needs a tool like SEMrush/SpyFu that we don't
     have — don't guess at ad spend)
   - Customer sentiment (G2/Capterra rating or review count changes)

   Update the existing profile file in place (same schema, bump
   `Last updated`), rather than creating a new file. If nothing changed in a
   section, leave it as is — don't pad the file with restated old info.

3. **For every Tier 2 company**, do a lighter pass — one search per company
   is usually enough unless something looks stale. Do a full deep refresh
   monthly instead of every week.

4. **Tier 3** — only touch these if asked. They were flagged as low/no
   overlap; don't spend research budget here by default.

4b. **Run the paid-search / ad sponsorship check.** From the repo root, run
   `python3 scripts/check_ad_keywords.py`. This calls SerpApi for every
   keyword in `ads-keywords.json` across India, San Francisco, and New York,
   and writes a dated summary to `data/ads-intelligence/YYYY-MM-DD.md`
   showing which companies are running sponsored ads on each keyword, and
   flagging where the sponsors differ by location.

   Requires `SERPAPI_KEY` to be set (via a local `.env` file — see
   README.md). If it's not set, the script exits with a clear error —
   don't try to fake this data, just note in the report that the ad check
   was skipped and why.

   Free-tier note: 13 keywords x 3 locations = 39 calls per run. Weekly
   cadence uses ~170/month. If usage errors show up, either trim
   `ads-keywords.json` or move this specific check to every other week.

5. **Never fabricate a fact.** If search doesn't surface something, write
   "Not publicly available" / "Not found in search" and move on. Every
   factual claim needs a source URL. This is used for real business
   decisions — a wrong fact is worse than a missing one.

6. **Write the report** to `reports/YYYY-MM-DD.md` (today's date) using this
   structure:
   - **What changed this week** — the only section a busy exec needs to
     read; bullet the actual deltas found in step 2/3, nothing else
   - **Tier 1 summary table** — company, one-line status, threat level
   - **Tier 2 summary table** — same, lighter
   - **Paid Search & Ad Intelligence** — pull the highlights from
     `data/ads-intelligence/YYYY-MM-DD.md` (step 4b): which companies are
     sponsoring which keywords, and call out any location differences.
     Link to the full file for detail.
   - **Notable watch items** — anything from Tier 3 or general market news
   - Link to each full profile file for anyone who wants depth

7. **Commit.** `git add -A && git commit -m "Weekly competitor update: <date>"`
   This is what makes the history useful — every week becomes a diffable
   snapshot.

## Profile file schema (keep this consistent — future updates depend on it)

Every file in `competitors/tier-1/` and `competitors/tier-2/` follows:

```markdown
# {Company Name}
**Tier:** ...
**Last updated:** YYYY-MM-DD
**Sources:** [links]

## Overview
## Pricing & Packaging
## Product & Roadmap
## Funding & Leadership
## Marketing & Positioning
## Marketing, Ads & SEO Signals
## Customer Sentiment
## Relevance to Sherlocks.ai
```

## Ground rules

- The only secret this repo uses is `SERPAPI_KEY`, and it lives in a local
  `.env` file that git ignores — never paste it into any tracked file,
  commit message, or report.
- Keep one file per competitor. Never merge multiple companies into one
  file — it breaks the diff-based change tracking.
- If a competitor list edit, tier change, or a fact you found looks wrong,
  flag it in the report rather than silently "fixing" it — a human should
  confirm before the source of truth changes.
