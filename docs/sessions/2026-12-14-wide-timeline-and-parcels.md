# 2026-12-14 — Wider Job Board timeline and multi-parcel jobs (V.2.5.5 → V.2.6.0)

First session with notes on this repo. Before this, `index.html` was edited elsewhere and uploaded
through the GitHub web page ("Add files via upload" commits).

## What we worked on

- **Timeline:** Paul wanted the Job Board schedule timeline to extend further across the page,
  stay centered, and not overlap the Notes section.
- **Parcels:** Paul now works vessels / barges carrying more than one cargo and asked for the
  best way to add parcels with different quantities and times. After the recommendation he chose
  the version **with a per-client email picker** (parcels on one vessel can go to different
  clients).

## What we decided and why

- **Timeline widens only at 1280px+,** where the Notes panel is docked on the right. Below that,
  Notes is a pop-up button and the timeline keeps the 752px column. Centered means equal
  clearance on both sides, so the width is page − 2 × 248px (Notes footprint + 20px gap), never
  narrower than the column. View-only logins have no Notes panel, so the gutter there is 14px.
- **Parcels live inside the vessel's job,** not as separate jobs. Separate jobs would mean
  typing arrival / docking / release twice and sending several emails for one vessel.
- **Parcel 1 = the job's existing fields; parcels 2+ in `job.parcels`.** Rejected: moving all
  cargo data into a new array. That would mean migrating live-synced data, and devices still on
  an older version would lose track of the cargo. With this model, old jobs are untouched and an
  older device simply carries `parcels` along unseen.
- **Shared vs per-parcel times:** vessel / tow times (EOSP, anchored, NOR, pilot, arrived,
  docked, inspector notified / arrived / onboard, initial inspection, released) are entered once.
  Per parcel: shore tank opened / closed, hose on / off, commenced, suspend, resumed, final
  inspector notified / arrived / onboard, completed, final inspection. Initial inspection was
  made shared on the reasoning that opening gauges usually cover all tanks; that is a one-flag
  change if wrong.
- **VEF stays one per job** (it is the vessel's).
- **Optional per-parcel Barge(s) and BV Job#** cover tows where each barge carries its own grade,
  and parcels nominated under their own job number. They only apply on multi-parcel jobs.
- **Email picker:** each email block ticks the parcels its client sees. One parcel ticked gives
  that client a normal-looking one-cargo update (their barges / Job#, shared vessel times plus
  their parcel's times). Several give vessel info once and a section per parcel. All ticked is
  stored as null, so new parcels join automatically.
- **Editor layout:** on multi-parcel jobs, Operation / Cargo / S/T move from Job information into
  the Parcels card. The per-parcel sections (Movement times, Volume, ETF, Rate) show the parcel
  named in their header; there's a picker in each header because the editor is long. On phones
  the picker takes its own row under the section title.
- **Version:** V.2.5.5 for the timeline, V.2.6.0 for parcels (shipped together).

## What changed

All in `index.html`:

- **Timeline:**
  - CSS block "Wide timeline" (`#timelineWrap` width / margin from `--pagew` and `--tlgut`)
  - a ResizeObserver that sets `--pagew` and redraws
  - `renderTimeline()` fills the wider box with empty days. `jobEnd` (the jobs' span) is kept
    for the range label and the Today button.
- **Parcels:**
  - **Data model:** `pcl:true` on per-parcel `MOVE_TIMES`; `P1_ID`, `PARCEL_FIELDS`,
    `PARCEL_KEYS`, `blankParcel`, `isMulti`, `parcelCount`, `ptarget`, `pview`, `fieldTarget`,
    `emailParcels`, `jobOpsCargo`
  - **Saved jobs:** `blankJob()` / `migrate()` updated
  - **Editor:**
    - Parcels card (`renderParcels`, `addParcel`, `removeParcel`, `selectParcel`)
    - `renderParcelSections()` split out of `renderEditor()`
    - `refreshParcelLabels()`
    - `renderTimes()` with two groups and per-parcel custom times (`data-cs="p"`)
    - the input / change handlers route through `fieldTarget()`
    - `syncRateTimes` / `syncRateQty` take a parcel index
  - **Image:** `docHTML(j, sel)` split into `docOneHTML`, `docMultiHTML` and the pieces
    `docMastHTML`, `docVolHTML`, `docEtfHTML`, `docRateHTML`, `docTailHTML`
  - **Email:** `buildSubject(j, ref, em)` follows the email's parcels; parcel checkboxes in
    `renderEmails()`
  - **Job Board:** rows and search list every parcel's operation / cargo
  - **Help:** `HELP_USING` sections 2, 3, 4 and 9 updated
- **Repo:** added `CLAUDE.md`, `HANDOFF.md`, this file, and `.gitignore`.

## Testing done (browser pane, local server)

- **Timeline:** checked at 1100, 1280 (with a page scrollbar), 1600 and 1920px and in view-only
  mode. It's centered with exactly 20px before Notes, unchanged below 1280px, and the round trip
  from a job back to the board keeps the scroll position.
- **Parcels:**
  - two- and three-parcel jobs: values stay per parcel, shared times show for all, rate auto-fill
    and calculators follow the selected parcel, labels update live
  - emails set to Parcel 1 only / Parcel 2 only / both: subjects
    (`LOAD/DISCH - HS VTB/ULSD`, parcel barge in the one-parcel subject), preview and Create
    image (720 × 1029 PNG)
  - removing Parcel 1 (Parcel 2 promoted, email reference remapped) and removing down to one
    parcel
  - an old single-cargo job shows no parcel UI and the same image
  - parcels survive a page reload
  - phone width: header pickers no longer overflow
- **Not tested:** Firebase sync with parcels; a real job.

## Problems and gotchas

- The browser pane refuses to drive `file://` pages, so the app was served with
  `python -m http.server 8765` (config in `.claude/launch.json`, excluded through
  `.git/info/exclude`). The first preview config was written to the session's old scratch folder
  because the working directory only moves at the end of a turn.
- Test jobs saved to the pane's IndexedDB for `localhost:8765` (opening a job persists it). They
  were cleared at the end.
- `git commit -F -` with a PowerShell here-string treated the message as a file path and
  committed nothing. Writing the message to a file and using `-F <file>` worked.
- **Phone headers:** with a long cargo name, the parcel picker overflowed the Movement times,
  Volume and Rate headers. Fixed by giving it its own row under 560px (`.card-h:has(.psel)`
  wraps).
- **Process:** the code was pushed before these notes were written. The notes went up in a
  second commit.

## Open questions and loose ends

- Is initial inspection really shared across parcels, or per parcel on sequential grades?
- VEF per job vs per barge.
- Whether timeline cards should show the cargoes.
- Firebase sync of a multi-parcel job across two devices, and devices still on 2.5.x.
