# Project Context

Last updated: 2026-12-02

## Current state

- Site is live at <https://lparsons.github.io/affl/> and current through the latest finalized week (deploy of `d78e068` on Dec 2 passed every step).
- CI (`.github/workflows/deploy.yml`) builds and deploys on push to `main`, and syncs Sleeper data on a schedule. In season: every 2 hours on Tuesday (11:37–23:37 UTC), Wednesday afternoon, and twice on Thursday.
- Scheduled runs skip both lint steps, so a lint problem can never block a data refresh. Lint still runs on push and pull requests.
- RuboCop is pinned in the `Gemfile` (`~> 1.93`). The pre-commit hook and CI both run `bundle exec rubocop`, and the hook blocks the commit if RuboCop can't run.

## In progress

None.

## Next steps

1. **Fix the homepage switching to the playoffs view too early (reported Dec 2).** The 2026 homepage shows only a top-4 "Championship Hunt" list, with no clinch status. Cause: `calculate_league_state` in `_plugins/sleeper_generator.rb` (~line 442) hard-codes `playoffs` to start on Dec 1, but the regular season runs through Week 14. So `_includes/home/playoffs.html` (top 4 only, no clinch badges) replaces `regular_season.html` (full standings, clinch badges and legend). Fix: base the phase on the Week 15 start from `league_calendar.rb` or on Sleeper's league status. Also improve `playoffs.html`: show all 6 seeds with badges, plus the Toilet Bowl teams.
2. **Fix the "Live Playoff Bracket" link, which opens a blank page (reported Dec 2).** It's in `_includes/home/playoffs.html` and points to `https://sleeper.com/leagues/<id>/playoffs`, which is probably not a real Sleeper route. Find the correct bracket URL, or render the bracket on the site from `winners_bracket`/`losers_bracket` (already fetched by `_scripts/update_standings.rb`). Check the "Current Matchups" (`/matchup`) link too.
3. Tuesday, Dec 8: confirm the site updated by early afternoon. If not, run the workflow by hand (GitHub app → Actions → Deploy AFFL to GitHub Pages → Run workflow).
4. If scheduled runs keep landing late, consider an external trigger (cron-job.org calling `workflow_dispatch` with a fine-grained token). Not done yet because the token expires silently.
5. Other computer: `git pull`, then `bundle install` so the pre-commit hook can run RuboCop.

## Known issues & gotchas

- GitHub starts scheduled workflows hours late or skips them under load (7–9 hours late on Tuesdays in Nov 2026). Don't rely on any single cron time.
- The pre-commit hook needs `git config core.hooksPath .githooks` on each machine, plus `bundle install`.
- `gh` CLI isn't installed on this machine; the public GitHub API via `curl` works for checking runs.
- Python isn't installed; use Ruby for scripting (for example, parsing JSON).

## Recent sessions

- **2026-12-02:** Site had stopped updating since Nov 27. Cause: a 143-character line in `league_calendar.rb` failed RuboCop, and the pre-commit hook had silently skipped lint because RuboCop wasn't installed. Fixed the line, skipped lint on scheduled runs, added Tuesday sync attempts, pinned RuboCop in the Gemfile, and made the hook fail loudly. Added this CONTEXT.md.
- **2026-11-30:** Trade deadline moved to Monday of Week 13, when Sleeper locks trades.
- **2026-10-13:** Seasons dashboard split into `seasons.html` + `assets/js/seasons-dashboard.js`; CI schedule switched to in-season multi-sync; pre-commit hook gained a conflict-marker check.
