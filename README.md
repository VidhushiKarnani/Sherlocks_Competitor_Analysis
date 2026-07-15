# Sherlocks.ai Competitor Intelligence

An automated, self-updating competitor tracker. This folder is a git repo —
open it with Claude Code from any computer and Claude already knows what to
do, because the instructions live in `CLAUDE.md`, not on any one machine.

## Quick start

1. Clone this repo on any machine: `git clone <repo-url>`
2. One-time setup for the paid-search check (skip if you've already done
   this on this machine): see "Ad/keyword sponsorship check" below.
3. `cd` into it and run `claude`
4. Type `/update-report` (or just ask "run the weekly competitor update")
5. Claude researches every tracked competitor, updates their profile files,
   runs the ad sponsorship check, writes a new dated report to `reports/`,
   and commits the changes

## Ad/keyword sponsorship check — one-time setup

This piece checks, via [SerpApi](https://serpapi.com), which companies are
running paid/sponsored ads on a list of tracked keywords (see
`ads-keywords.json`), across India, San Francisco, and New York — and flags
when the sponsors differ by location. It needs a free API key:

1. Sign up at [serpapi.com/users/sign_up](https://serpapi.com/users/sign_up)
   — free plan, no credit card required.
2. Once logged in, go to **Your Account** and copy your **Private API Key**.
3. In this repo folder, copy `.env.example` to a new file named `.env`
   (`cp .env.example .env`), then open `.env` and paste your key in place
   of `paste_your_real_key_here`.
4. That's it — `.env` is already gitignored, so your key never gets
   committed or pushed. Each teammate running this needs their own `.env`
   with their own key (keys aren't shared through the repo).

To run this check on its own (outside the full weekly update):
`python3 scripts/check_ad_keywords.py`

## What's in here

- `CLAUDE.md` — the instructions Claude follows. Read this to understand
  exactly how the automation works.
- `competitors.yaml` — the list of who's tracked, and at what depth (tier).
  Edit this file directly to add, remove, or re-tier a competitor.
- `competitors/tier-1/`, `tier-2/`, `tier-3/` — one markdown file per
  competitor, always up to date as of its "Last updated" date.
- `company/sherlocks-ai.md` — our own baseline profile, for comparison.
- `reports/` — one dated snapshot report per run. Never overwritten, so you
  can always look back.
- `ads-keywords.json` — the keyword + location list for the paid-search
  check. Edit directly to add/remove keywords or locations.
- `scripts/check_ad_keywords.py` — runs the paid-search check via SerpApi.
- `data/ads-intelligence/` — dated summaries and raw data from that check.

## How "change tracking" works

Every weekly update edits the competitor files in place and commits them.
Git's own history is the change log — run `git log -p competitors/tier-1/resolve-ai.md`
on any file to see exactly what changed, when, in that company's profile.
No separate changelog to maintain.
