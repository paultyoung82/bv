# HANDOFF

_Last updated: 14 Dec 2026 (fifth session, V.3.0.1 pushed)_

## Where we left off

**V.3.0.1 is pushed.** V.3.0.0 added a **Boat map** card at the top of the Job Board: every
job's boat drawn at its terminal, with the dot's shape set by the times logged and its colour by
the status. It is free (USGS and NOAA maps, no tracking service).

On Paul's real board (14 placed boats), the V.3.0.0 labels merged into one tall column. In V.3.0.1
the labels spread right and left of their terminal and stay on the visible map. Paul still needs
to check V.3.0.1 on his real board (desktop and phone).

- **V.2.7.0:** Update History removed (Last Update Sent stays), Create image copies to the
  clipboard, auto-sizing Comments, quick phrases, a Units picker.
- **V.2.8.0:** import from a BV report PDF or pasted text, per-barge open / close figures, Find
  thread, automatic status, operation + cargo on timeline cards. Pushed 14 Dec.
- **V.2.9.0:** In-transit difference. Pushed 14 Dec.
- **V.3.0.0:** Boat map on the Job Board. Pushed 14 Dec.
- **V.3.0.1:** Boat map labels spread both sides and fit the map; phone label size fix. Pushed 14 Dec.

- **History:**
  - `docs/sessions/2026-12-14-wide-timeline-and-parcels.md`: V.2.6.0.
  - `docs/sessions/2026-12-14-2-phrases-units-report-import.md`: V.2.7.0 and V.2.8.0.
  - `docs/sessions/2026-12-14-3-in-transit-difference.md`: V.2.9.0, plus the map research
    (what live-position services do and don't allow).
  - `docs/sessions/2026-12-14-4-boat-map.md`: V.3.0.0.
  - `docs/sessions/2026-12-14-5-map-labels.md`: V.3.0.1 (label layout).
  - Earlier versions were uploaded through the GitHub web page without notes.

## What the app does (V.3.0.1)

- **Job Board:** a row per job (boat, barges, Job#, every parcel's operation / cargo, port, first
  lines of comments), status chips, "sent X ago" staleness, search.
- **Boat map** (card above the timeline; `renderFleet`, called from `renderJobs`):
  - **Background:** Street (USGS road map, the default), Satellite (USGS aerial photos) or Chart
    (NOAA nautical chart). Leaflet 1.9.4 is lazy-loaded from cdnjs. The choice is saved per device
    (`bv_fleet_base`).
  - **Position:** each job sits at its port's spot (`port.lat` / `port.lon`, set with Place / Move
    spot). Ports without one are listed under the map.
  - **Shape** comes from the logged times (job + parcels):
    - dashed ring = arriving (ETA)
    - hollow = waiting (N.O.R.T, Arrived, …)
    - solid = alongside (Docked, Hose on, …, or 0.0)
    - faded = departed (12 h after Released, then hidden)
  - **Colour** = the status chip colour (`STATUS_COLORS`).
  - **Label:** boat (barges), then cargo · terminal.
  - **Popup:** status, ETA, latest times, Open job, Live map (the boat's VesselFinder map) and
    Move spot.
  - **Which jobs:** active only; Show completed adds 2.0+ faded. The map follows the search box.
  - **Phone:** starts folded; Leaflet loads only when opened.
  - **Labels:** each takes the nearest free slot beside its own terminal, right or left, with a
    short line back. They stay inside the visible map and are re-laid out after every zoom or pan
    (not while a popup is open). Fit all zooms out a step or two if the labels need room.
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
- **In-transit difference** (card between Movement times and Volume comparison, per parcel):
  - Keys `itLoad` (Vsl/Bg departure, loadport), `itDisp` (Vsl/Bg arrival, disport) and
    `itBarge: [{name, load, disp}]`.
  - Difference = disport arrival − loadport departure (a loss is negative); % is of the
    loadport departure.
  - **Linked by operation:** on DISCH, a blank `itDisp` uses Vsl/Bg arrival; on LOAD, a blank
    `itLoad` uses Vsl/Bg departure. Per-barge rows link to the Volume comparison barge of the
    same name. A typed figure overrides; clearing it links again. Nothing derived is stored.
  - Per-barge totals drive the two figures (read-only while rows have numbers).
  - `incTransit` (switch in the card and on Preview) is unset on new jobs (= off); the first
    typed figure turns it on. Blanks print "Pending". `incItBarge` prints the barge table.
  - Import: a LOAD report on a DISCH job (or the reverse) offers only its departure (arrival)
    figures as in-transit values, merged into barge rows by name.
- **Editor:** Job information, **Parcels**, Email blocks, Movement times, In-transit difference,
  Volume comparison,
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

- [ ] **Paul: place each terminal on the Boat map** (Place under the map; Satellite helps). Spots
      sync to every device.
- [ ] **Paul: open the Boat map on the work network** to check that Leaflet (cdnjs), USGS and NOAA
      load. NOAA's chart can take up to ~40 s when its server is cold.
- [ ] **Paul: check V.3.0.1's label spread on his real board,** desktop and phone. Then run it for
      a few days and send tweaks (phase rules, label, what shows when).
- [ ] **Maybe: shorter labels on phones.** With many boats (e.g. 14 with Show completed), a few
      labels spill past a phone's edge. Options: one-line labels (boat + barges) on phones.
- [ ] **Later, optional: live dots.** The Open Waters API could add live positions if they confirm
      an internal tool can use the free tier (hello@openwaters.io); otherwise it is $49/mo. The
      research is in `docs/sessions/2026-12-14-3-in-transit-difference.md`.
- [ ] **Paul: try In-transit on a live job,** including a LOAD report imported into a DISCH job.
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
- **In-transit links are computed, not stored** (`computeTransit`): a blank figure shows the
  linked Volume comparison value as a grey italic placeholder. Storing the linked number would
  freeze it when the Volume figure changes later. Older devices simply don't show the section.
- **`incTransit` unset means off:** `migrate()` doesn't set it. `transitAutoOn` turns it on at
  the first typed figure only while it is unset, so a job switched off by hand stays off.
- **Boat map:**
  - **Live positions are not possible for free.** VesselFinder / MarineTraffic / MyShipTracking
    embeds take one boat, and their private endpoints are off limits. A page can't read inside
    their frames. So the map is derived from job data; Live map opens the per-boat embed.
  - **No OpenStreetMap tiles.** OSM blocked the app ("Access blocked … tile usage policy") when
    opened from disk. USGS (public domain) replaced it; CARTO / Esri free tiers are non-commercial.
  - **NOAA:** use the WMS endpoint (`NOAA_WMS`). The cached tile / WMTS endpoints 404 for Houston.
    512px tiles keep the request count down; the first requests can take 18 to 40 s.
  - **Spots live on ports:** older devices keep the extra `lat` / `lon` because they save whole
    port objects. The map never writes jobs.
  - **Leaflet `loading` fires during `addTo`:** set `fleet.base` first, or the badge never shows.
  - **Label layout (`fleetDraw`):**
    - It is slot placement with a cost per slot: rows away, the left side, leaving the terminal,
      running off the map (1000 + 20/px), or a second column (+450).
    - Terminals take turns in rounds; slots never overlap another label or terminal dot.
    - It returns the total cost, and `fleetFit` uses that to pick the zoom (fit, −1, −2; +120 per
      step out).
    - It is redone on `moveend`, except while a popup is open (`fleet.popOpen` /
      `fleet.relayout`).
  - **Label sizes:** `fleetTextW` measures labels on a canvas, so it must match the `.flbl` CSS.
    Row spacing `S` (38 / 34 px) must exceed the label height (33 / 29 px).
    - The phone `.flbl` rules must come **after** the base `.flbl` rules. In V.3.0.0 they came
      first, so phones drew desktop-size labels into phone-size slots.
  - **Colours:** dots use `STATUS_COLORS` (chips), not the vivid `DOT_COLORS` (job list sidebar).
    The arriving ring uses the chip colour when the chip text is white.
  - **Leaflet's z-indexes** are contained by `#fleetMap{isolation:isolate; z-index:0}`, so they
    don't cover the top bar, Notes or overlays.
- **Line endings:** `index.html` is CRLF. `sed -i` in Git Bash rewrote it as LF; edit it with
  Python scripts that write CRLF back.
- **IndexedDB cleanup in tests:** `deleteDatabase` is blocked while the app page has the database
  open. Navigate to another page on the same origin first.
- **Testing:** no Node or test suite here; test in the browser pane over `python -m http.server`.
  The pane denies clipboard writes and doesn't support `prompt()`, so stub them in tests.
  On Windows PowerShell, `git commit -F -` with a here-string fails: write the message to a file.

## Next step

Paul updates his devices to V.3.0.1 (hard refresh), checks the Boat map label spread on his real
board, places any remaining terminals, and runs it on live jobs. He also still needs to try Import report and the In-transit difference on live jobs. Then
he sends back anything that looks wrong.
