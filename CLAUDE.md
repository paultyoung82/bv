# CLAUDE.md

## Project

**BV Update App** ("BV Updates") is a single-page web app Paul uses on phone and desktop to run
Bureau Veritas marine cargo inspection jobs. Each job tracks the vessel / barges, movement times,
volume comparison, ETF and rates, and it turns that into a branded update image plus a pre-filled
email for each client. A Job Board lists the jobs with a schedule timeline; Notes are shared across
jobs. Optional Firebase live sync shares one Job Board across devices.

| File | Role |
|---|---|
| `index.html` | The whole app: HTML, CSS and JS in one file (about 3,800 lines) |

- **Hosting:** GitHub Pages serves `main` at https://paultyoung82.github.io/bv/. A push to `main`
  is a release: Pages rebuilds in about a minute.
- **Data:** jobs, boats, ports, clients and notes live in the browser (IndexedDB, with a
  localStorage fallback) and in Firebase when sync is on. They are never in this repo.

Read `HANDOFF.md` for current state and `docs/sessions/` for history.

## Session routine

- **At the start of every session:** read `HANDOFF.md` and the 3 most recent files in
  `docs/sessions/`, then give me a short synopsis of where we left off and what's left.
- **When I say "wrap up":** write a new `docs/sessions/` file summarizing the session, update
  `HANDOFF.md`, and ask me before committing and pushing to GitHub.

## Working rules

- **The repo is public.** Never commit job data, client names or emails, `bv_jobs_backup.json`
  exports, Firebase config, or screenshots of real jobs.
- **Never rename a field's `k:"..."` key** (`JOB_FIELDS`, `MOVE_TIMES`, `VOL_FIELDS`, etc.). The
  keys are the saved data; labels (`l:"..."`) are safe to change.
- **Stay backward compatible.** Devices may run an older version against the same Firebase data,
  and sync writes the whole job object. Add fields; don't move or reshape existing ones. Update
  `migrate()` for anything new.
- **Bump `APP_VERSION`** (top of the script) on every change you push. It shows in the header.
- **Update the help text** (`HELP_USING`) when a feature changes.
- **Test in the browser before pushing.** There is no test suite. Serve the folder with
  `python -m http.server 8765 --bind 127.0.0.1` (the preview config lives in the git-excluded
  `.claude/launch.json`); the browser pane can't drive a `file://` page. Test data you create there
  lands in that origin's IndexedDB: clear it afterwards.
