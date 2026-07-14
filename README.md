# Sherlocks.AI Competitor Intelligence

Automated, weekly-refreshed competitor analysis for Sherlocks.AI (AI SRE / AI root-cause
analysis / AI incident management space).

- **What this tracks:** funding rounds, GTM strategy, paid-search (SEM) keyword bidding,
  new competitor features/blogs/events/customers, relevant industry news, and how
  Sherlocks.AI's own content is performing in search.
- **How it updates:** a scheduled Claude run executes [`CLAUDE.md`](./CLAUDE.md) once a
  week, updates the files in [`data/`](./data), writes a digest to `runs/<date>/summary.md`,
  and commits the result. Any Claude instance with this repo checked out can run it —
  the spec is fully self-contained.
- **Where to look first:** the latest file in `runs/` for a human-readable weekly digest,
  or `data/competitors.csv` for the current-state snapshot of every tracked competitor.

## Layout

```
data/
  competitors.csv       current snapshot: threat level, funding, valuation, keywords, domain
  keywords_sem.csv       which competitors bid on which search keywords
  gtm_strategy.csv        positioning, segment, pricing, channels, partnerships
  funding_history.csv     append-only log of every funding round observed
  changelog.csv           append-only log of new competitor features/blogs/events/customers
  news_monitor.csv        append-only log of relevant industry news
  seo_performance.csv     weekly log of Sherlocks.AI's own search performance
runs/
  <YYYY-MM-DD>/summary.md   human-readable digest per weekly run
```

Seed data was migrated from the team's original Google Sheet on 2026-07-14.
