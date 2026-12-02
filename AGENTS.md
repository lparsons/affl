# The Art of Fantasy Football League (AFFL) - Agent Guide

This file holds standing instructions: what the project is, how it is built, and the conventions to follow. **Current status lives in [CONTEXT.md](CONTEXT.md).** Read it at the start of a session and update it at the end (the `wrap` skill does this). Don't record status, recent changes, or to-do lists here.

## Project Overview

The Art of Fantasy Football League (AFFL) website is a Jekyll-based static site designed to showcase league information, constitution rules, history, record book, and season schedule. It features live integration with the Sleeper API and automated milestone calendar calculations.

- **Main Technologies:** Jekyll 4, Ruby 3.2, Liquid, Sass, Sleeper API, GitHub Actions.
- **Hosting Target:** GitHub Pages (`https://lparsons.github.io/affl/`).
- **CI/CD:** `.github/workflows/deploy.yml` builds and deploys on every push to `main`, and syncs Sleeper data on a schedule (several times on Tuesdays in season, plus Wednesday and Thursday for stat corrections). Lint runs on push and pull requests but is skipped on scheduled runs, so it can never block a data refresh.

## Core Architecture

- **Data Integration & Plugins:**
  - `_plugins/league_calendar.rb`: Automatically calculates NFL Kickoff (Thursday after Labor Day) and all subsequent milestone dates (Keepers, Draft, Claims, Trade Deadline, Playoffs, Pro Bowl). Detects anomalies and displays warning alerts if dates are suspicious. Supports overrides via `_config.yml`.
  - `_plugins/sleeper_generator.rb`: Fetches historical seasons and career team profiles via Sleeper API during build; generates all-time record books and team profile pages. Enforces completed-week thresholds (`last_scored_leg` / standings games played) so in-progress and unplayed matchups never pollute season superlatives, career logs, nail-biters, or shootouts.
  - `_scripts/update_standings.rb`: Standalone script to pull live standings and matchups for all seasons from Sleeper and write JSON data to `_data/seasons/` (including `last_scored_leg`).
- **Pages & Components:**
  - `index.md`: Dynamic homepage dashboard with upcoming milestone countdown banner and season phase switching (`predraft`, `regular_season`, `playoffs`, `offseason`).
  - `rules.md`: Complete league constitution and governance rules.
  - `schedule.md`: Interactive milestone timeline and recurring in-season deadlines.
  - `seasons.html`: Interactive seasons dashboard template backed by `assets/js/seasons-dashboard.js` (with podiums, awards, historical standings, and completed matchup showcases).
  - `records.md`: All-time record book and hall of champions.
  - `about.md`: League mission, roster format, scoring summary, and contact information.

## Conventions

- Keep `.md` files pure Markdown. Pages with substantial client-side JavaScript use an `.html` template plus a separate file in `assets/js/` (as `seasons.html` does with `assets/js/seasons-dashboard.js`), so the linters can see all the code.
- Never let in-progress or unplayed weeks into season superlatives, career logs, or matchup showcases. Limit calculations to completed weeks (`completed_weeks_limit`, from Sleeper's `last_scored_leg`) and skip matchups with zero points. The dashboard UI also checks `winner_points > 0 && loser_points > 0 && total_points > 0` before rendering matchup cards and single-game highs.
- Ruby must pass RuboCop (config in `.rubocop.yml`, max line length 140). Markdown must pass markdownlint.

## Building and Running Locally

- **Install Dependencies:** `bundle install`
- **Serve Locally:** `.\bin\jekyll.cmd serve` or `bundle exec jekyll serve` (Accessible at `http://localhost:4000`).
- **Build Site:** `.\bin\jekyll.cmd build` or `bundle exec jekyll build`
- **Update Sleeper Data:** `ruby _scripts\update_standings.rb` (or `.\update_affl.bat`)
- **Lint Markdown:** `npx markdownlint-cli "**/*.md"` (Auto-fix with `--fix`)
- **Lint Ruby:** `bundle exec rubocop _plugins/ _scripts/` (Auto-correct safe offenses with `-a`). RuboCop is pinned in the `Gemfile`, so this matches CI exactly.
- **Enable Git Hook:** `git config core.hooksPath .githooks`. The pre-commit hook checks for conflict markers, lints staged Markdown, and lints staged Ruby with RuboCop. It blocks the commit if RuboCop can't run, so run `bundle install` first.

### Setting Up Another Computer

1. Clone or pull the repository: `git pull origin main`
2. Run `bundle install`.
3. Enable the hook: `git config core.hooksPath .githooks`
4. Update Sleeper data: `.\update_affl.bat` or `ruby _scripts\update_standings.rb`
5. Run the local server (`.\bin\jekyll.cmd serve`) and check the seasons dashboard and completed weeks.

---

## 📋 Sleeper App Configuration Checklist (For Commissioner)

When setting up the 2026 season in the Sleeper App/Web:

- [ ] **Draft Date & Time:** Schedule slow snake draft for **Sunday, August 30, 2026 @ 9:00 AM**.
- [ ] **Keeper Deadline:** Set to **"1 week before draft"** (resolves to **August 23, 2026** for the Aug 30 draft).
- [ ] **Max Keepers:** Set to **1 Keeper** per team (Round 1 pick forfeited).
- [ ] **Draft Order:**
  - Assign non-playoff teams picks 1–6 in reverse order of lower bracket finish (12th place gets Pick 1, 11th gets Pick 2, ..., 7th gets Pick 6).
  - Assign Toilet Bowl Winner Pick **2.01** (or 1.01 if keeping no player) in the first round post-keepers.
  - Assign playoff teams picks 7–12 in reverse order of championship bracket finish (6th place gets Pick 7, 5th gets Pick 8, ..., 1st place gets Pick 12).
- [ ] **Divisions:** Confirm 2 Divisions (**Yin** and **Yang**), 6 teams each.
- [ ] **Playoff Schedule:** 6 Teams, 3 Weeks (Weeks 15, 16, and 17; Top 2 seeds get 1st-round byes).
- [ ] **Trade Deadline:** Set to **Week 13**.
- [ ] **LeagueSafe:** Create LeagueSafe pool for 2026 dues and post link in Sleeper chat.
- [ ] **Dues Enforcement:** Verify all 12 teams are paid in full or arranged prior to the NFL season opener kickoff; apply Sleeper transaction freeze to any unpaid managers.
