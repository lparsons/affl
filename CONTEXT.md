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

1. **Fix the homepage switching to the playoffs view on Dec 1, a phase too early** ([#1](https://github.com/lparsons/affl/issues/1)). `calculate_league_state` in `_plugins/sleeper_generator.rb` hard-codes the date, so the top-4-only `playoffs.html` replaces the full standings with clinch badges until Week 15.
2. **Fix the "Live Playoff Bracket" link, which opens a blank page** ([#2](https://github.com/lparsons/affl/issues/2)). It points to `sleeper.com/leagues/<id>/playoffs`, probably not a real Sleeper route.
3. Tuesday, Dec 8: confirm the site updated by early afternoon. If not, run the workflow by hand (GitHub app → Actions → Deploy AFFL to GitHub Pages → Run workflow).
4. If scheduled runs keep landing late, consider an external trigger (cron-job.org calling `workflow_dispatch` with a fine-grained token). Not done yet because the token expires silently.
5. Other computer: `git pull`, then `bundle install` so the pre-commit hook can run RuboCop.

## Known issues & gotchas

- GitHub starts scheduled workflows hours late or skips them under load (7–9 hours late on Tuesdays in Nov 2026). Don't rely on any single cron time.
- The pre-commit hook needs `git config core.hooksPath .githooks` on each machine, plus `bundle install`.
- `gh` CLI is installed and signed in on this machine (as of Dec 2). Shells that were already open may need `C:\Program Files\GitHub CLI` added to `PATH`.
- Python isn't installed; use Ruby for scripting (for example, parsing JSON).

## Recent sessions

- **2026-12-02:** Site had stopped updating since Nov 27. Cause: a 143-character line in `league_calendar.rb` failed RuboCop, and the pre-commit hook had silently skipped lint because RuboCop wasn't installed. Fixed the line, skipped lint on scheduled runs, added Tuesday sync attempts, pinned RuboCop in the Gemfile, and made the hook fail loudly. Added this CONTEXT.md.
- **2026-11-30:** Trade deadline moved to Monday of Week 13, when Sleeper locks trades.
- **2026-10-13:** Seasons dashboard split into `seasons.html` + `assets/js/seasons-dashboard.js`; CI schedule switched to in-season multi-sync; pre-commit hook gained a conflict-marker check.
