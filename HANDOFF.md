# HANDOFF

_Last updated: 14 Dec 2026 (end of second session, V.2.8.0 built)_

## Where we left off

**V.2.8.0 is built and tested locally, not pushed yet.** V.2.6.0 (multi-parcel jobs, wider
timeline) stays live until this is pushed. V.2.8.0 includes everything from V.2.7.0.

- **V.2.7.0:** Update History removed (Last Update Sent stays), Create image copies to the
  clipboard, auto-sizing Comments, quick phrases, a Units picker.
- **V.2.8.0:** import from a BV report PDF or pasted text, per-barge open / close figures, Find
  thread, automatic status, operation + cargo on timeline cards.

- **History:**
  - `docs/sessions/2026-12-14-wide-timeline-and-parcels.md`: V.2.6.0.
  - `docs/sessions/2026-12-14-2-phrases-units-report-import.md`: V.2.7.0 and V.2.8.0.
  - Earlier versions were uploaded through the GitHub web page without notes.

## What the app does (V.2.8.0)

- **Job Board:** a row per job (boat, barges, Job#, every parcel's operation / cargo, port, first
  lines of comments), status chips, "sent X ago" staleness, search.
- **Automatic status:**
  - Commenced or Hose on moves a 1.x or blank status to 0.0 Working.
  - Completed or Hose off moves 1.x or 0.0 to 2.0 Completed, and only once every parcel is done.
  - Anything at 2.0 or later is never changed. It runs on time edits and after an import.
- **Schedule timeline:** a card per job at its ETA, showing operation + cargo, Job# and ETA. At
  1280px+ it widens past the job list, centered, stopping 20px short of the docked Notes panel
  (view-only logins: nearly full width).
- **Import report** (Job information button): drop a BV report PDF or paste text.
  - pdf.js is loaded from cdnjs on first use. Nothing is uploaded.
  - `parseReport` reads the Time Log (movement times, shore tanks), the Summary of Figures
    (shore, arrival, departure, VEF, per-barge rows) and the header (Job#, operation, cargo).
  - A review list shows new vs current values (empty fields ticked) and lets unmatched timed
    lines go to any time box or a custom time.
  - Values go to the parcel being edited.
- **Per-barge figures** (`bargeQty: [{name, open, close}]`, per parcel):
  - Rows start from Barge(s), and their totals fill and lock Vsl/Bg arrival / departure.
  - A Preview checkbox (`incBargeQty`) prints the table in the image.
- **Editor:** Job information, **Parcels**, Email blocks, Movement times, Volume comparison,
  ETF (current / fixed quantity), Load / discharge rate, Operational Comments, live VesselFinder
  map.
- **Last Update Sent:** stamped by Open email / Mail via Shortcut, editable by tapping the tag
  in the Job information header; drives the board's "sent X ago" and OVERDUE warnings. There is
  no Update History log any more.
- **Units** (`qtyUnit`: blank, BBLS, GALS, MT, LT, M3): per job, or per parcel on multi-parcel
  jobs. Blank prints no unit. Otherwise it prints in the volume table heading ("Figures (MT)") and
  after the ETF and rate quantities.
- **Operational Comments:** the box grows and shrinks to fit the text. **Quick phrases** under it
  insert a saved phrase on its own line; + Save phrase saves the selected text; Edit phrases
  rewords, reorders, deletes. Phrases sync (meta doc `phrases`).
- **Parcels:**
  - Parcel 1 is the job's own fields; parcels 2+ are in `job.parcels`.
  - Per parcel: cargo, operation, S/T, units, optional Barge(s) and BV Job#, its own movement
    times (`pcl:true` in `MOVE_TIMES`), custom times, volume, ETF, rate.
  - Shared: Job#, boat, barges, port, VEF, status, ETA, vessel / tow times.
  - Switch parcels with the tabs in the Parcels card or the picker in each section header.
- **Email blocks:** To / CC / ref / subject / relay tag, saved clients, and on multi-parcel jobs a
  "Parcels in this update" picker (`em.parcels`: null = all, else parcel ids; Parcel 1 = `"p1"`).
  **Find thread** (block header and Preview page) copies the REF# for Outlook search, since Paul
  replies all in the existing thread.
- **Preview & image:** the update follows the selected email's parcels. One parcel = the normal
  one-cargo layout; several = vessel info and times once, then a section per parcel.
  **Create image copies the PNG to the clipboard** (Copy image / Share / Save PNG remain).
- **Sync / backup:** Firebase live sync (newest edit wins per job), JSON export / import.

## Still to do

- [ ] **Push V.2.8.0** (waiting on Paul's OK).
- [ ] **Paul: try Import report on real jobs:**
  - drop a PDF on desktop and pick one on the phone
  - check that the PDF reader loads on the work network (cdnjs)
  - send any report whose events land in the wrong box or end up under "Other lines"
- [ ] **Paul: try per-barge figures and Find thread** on a live job.
- Dropped in the 14 Dec questions:
  - a delay log
  - archiving old jobs
  - changing the 12 h / 16 h overdue timing
  - sending through Microsoft 365 (IT won't approve)
  - reply text
- Low value, ask before building: an Outlook-on-the-web compose button (Paul rarely uses Open
  email).
- [ ] **Paul: check the auto-copy on each device:** Create image, then paste into an email. The
      test browser blocks all clipboard writes, so the real copy is untested.
- [ ] **Check quick phrases sync** to a second device. If they don't appear, the Firestore rules
      may only allow the older meta docs: allow `users/{uid}/meta/phrases`.
- [ ] **Paul: run a real multi-parcel job** (2+ cargoes, ideally two clients) and send tweaks.
- [ ] **Paul: update every device** (hard refresh, check the header). Older versions still print
      a job's old Update History in the image, and can't show units, phrases or per-barge rows.
- [ ] **Check Firebase sync** with a multi-parcel job between two devices. Tested locally only.
- [ ] **Decide:** initial inspection is shared and final inspection is per parcel. Change by
      adding / removing `pcl:true` on the `MOVE_TIMES` entry.
- [ ] **Decide:** VEF is one per job. Per barge or per parcel would be a new parcel key.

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
- **Update History removed, data kept:** `updateHistory` stays on old jobs (never deleted) and in
  `blankJob()` for older devices; nothing writes or shows it now.
- **Clipboard copy must start inside the tap:** `generateImage()` calls `clipboard.write` with a
  `ClipboardItem` holding a *promise* of the PNG, before awaiting the render. Awaiting first loses
  the user gesture (Safari refuses; Chrome's window can expire).
- **Units default blank,** so old jobs print exactly as before and a wrong default never reaches
  a client. A new parcel copies the last parcel's units and operation.
- **Comments box** is `textarea.fit` (autosized), not `.grow`: `.grow` textareas take part in
  Enter-moves-down navigation, and Comments must keep Enter = new line.
- **`.grid1` is `minmax(0,1fr)`:** with plain `1fr`, one long nowrap phrase button widened the
  whole Comments card on phones.
- **Timeline width:** `--pagew` (page width without the scrollbar) is set from JS by a
  ResizeObserver; the CSS gutter is 248px (12 + 216 Notes panel + 20 gap). The same observer
  re-fits editor textareas when the width changes.
- **Import parser** (`IMPORT_EVENTS`, `parseReport`):
  - **Tuned on 11 real BV reports**, which live only in Paul's `Downloads\Example Jobs Logo`.
    Never commit them or their text.
  - **To re-test:** copy them into the git-excluded `.claude/testpdf/`, fetch them in the page,
    run `parseReport(await pdfToText(buf))`, then delete the folder.
  - **Event regexes:** first match wins, so order matters. Generic "arrived" comes after the
    inspector rules. "Commenced … hose connection / arm disconnection" is excluded from hose on /
    off.
  - **Time Log section:** read from its title to the page break. Other pages carry date-times
    (shore tank gauges, key meeting) that must not become events.
- **Per-barge totals own arrival / departure:** while any row has numbers, `vArr` / `vDpt` are
  read-only and `applyBargeTotals` rewrites them. "Remove per-barge figures" keeps the last
  totals.
- **Automatic status only moves forward** from 1.x / blank / 0.0 and never touches 2.0+. A 1.x
  status that comes after the operation (e.g. 1.4 Testing Underway) can still be moved when
  Completed is typed; change the status by hand if needed.
- **IndexedDB cleanup in tests:** `deleteDatabase` is blocked while the app page has the database
  open. Navigate to another page on the same origin first.
- **Testing:** no Node or test suite here; test in the browser pane over `python -m http.server`.
  The pane denies clipboard writes and doesn't support `prompt()`, so stub them in tests.
  On Windows PowerShell, `git commit -F -` with a here-string fails: write the message to a file.

## Next step

Paul's OK to push V.2.8.0, then try Import report on a live job's report and send back any event
that lands in the wrong box.
