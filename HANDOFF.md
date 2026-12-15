# HANDOFF

_Last updated: 14 Dec 2026 (end of session)_

## Where we left off

**V.2.6.0 is pushed and live** at https://paultyoung82.github.io/bv/ (commit `536c414`). It adds
multi-parcel jobs (several cargoes on one vessel or tow, with per-client email picking) and a
wider Job Board timeline. **Not yet used on a live job**, and Firebase sync with a multi-parcel
job hasn't been tried. That's the next step.

- **History:** `docs/sessions/2026-12-14-wide-timeline-and-parcels.md` (the first session with
  notes; earlier versions were uploaded through the GitHub web page without notes).

## What the app does (V.2.6.0)

- **Job Board:** a row per job (boat, barges, Job#, every parcel's operation / cargo, port, first
  lines of comments), status chips, "sent X ago" staleness, search.
- **Schedule timeline:** a card per job at its ETA. At 1280px+ it widens past the job list,
  centered, stopping 20px short of the docked Notes panel (view-only logins: nearly full width).
- **Editor:** Job information, **Parcels**, Email blocks, Movement times, Volume comparison,
  ETF (current / fixed quantity), Load / discharge rate, Operational Comments, live VesselFinder
  map.
- **Parcels:**
  - Parcel 1 is the job's own fields; parcels 2+ are in `job.parcels`.
  - Per parcel: cargo, operation, S/T, optional Barge(s) and BV Job#, its own movement times
    (`pcl:true` in `MOVE_TIMES`), custom times, volume, ETF, rate.
  - Shared: Job#, boat, barges, port, VEF, status, ETA, vessel / tow times.
  - Switch parcels with the tabs in the Parcels card or the picker in each section header.
- **Email blocks:** To / CC / ref / subject / relay tag, saved clients, and on multi-parcel jobs a
  "Parcels in this update" picker (`em.parcels`: null = all, else parcel ids; Parcel 1 = `"p1"`).
- **Preview & image:** the update follows the selected email's parcels. One parcel = the normal
  one-cargo layout; several = vessel info and times once, then a section per parcel.
- **Sync / backup:** Firebase live sync (newest edit wins per job), JSON export / import.

## Still to do

- [ ] **Paul: run a real multi-parcel job** (2+ cargoes, ideally two clients) and send tweaks.
- [ ] **Paul: update every device** (hard refresh, check the header says V.2.6.0). A device on
      2.5.x keeps the parcels it syncs but can't show or edit them.
- [ ] **Check Firebase sync** with a multi-parcel job between two devices. Tested locally only.
- [ ] **Decide:** initial inspection is shared and final inspection is per parcel. Change by
      adding / removing `pcl:true` on the `MOVE_TIMES` entry.
- [ ] **Decide:** VEF is one per job. Per barge or per parcel would be a new parcel key.
- [ ] **Optional:** show cargo(es) on the timeline cards.

## Decisions and gotchas

- **Parcel model:** Parcel 1 stays in the job's flat fields so old jobs and older devices are
  untouched. Rejected: moving all cargo data into a parcels array (a migration under live sync)
  and one job per parcel (vessel times typed twice, separate emails).
- **`pview(j, idx)`** merges the job with a parcel into one job-shaped object. `computeVol`,
  `computeEtf*`, `computeRate`, `timeRows`, `buildSubject` and `docOneHTML` read that, so they
  needed no parcel logic. Parcel objects must only hold `PARCEL_KEYS` (+ `pCustomTimes`), or they
  would shadow job fields.
- **Edits route through `fieldTarget(j, k)`:** parcel keys go to the parcel being edited
  (`state.pIdx`), everything else to the job.
- **Removing Parcel 1** moves Parcel 2 into the job's fields and remaps email references to
  `"p1"`. Removing down to one parcel turns the job back to one cargo: its own Barge(s) / Job#
  become the job's, its custom times rejoin the job's list, and emails reset to all.
- **Generated subjects follow the parcel ticks;** a hand-typed subject is kept.
- **Timeline width:** `--pagew` (page width without the scrollbar) is set from JS by a
  ResizeObserver; the CSS gutter is 248px (12 + 216 Notes panel + 20 gap).
- **Testing:** no Node or test suite here; test in the browser pane over `python -m http.server`.
  On Windows PowerShell, `git commit -F -` with a here-string fails: write the message to a file.
