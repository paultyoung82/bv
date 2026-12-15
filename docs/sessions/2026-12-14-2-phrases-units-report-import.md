# 2026-12-14 (2) — Phrases, units, report import, per-barge figures (V.2.7.0 + V.2.8.0)

Second session of the day, right after V.2.6.0 (multi-parcel jobs) went live. Two rounds of
work, pushed together:

- **V.2.7.0:** Update History removed, Create image copies to the clipboard, auto-sizing
  comments, quick phrases, a Units picker.
- **V.2.8.0:** import from a BV report PDF or pasted text, per-barge open / close figures, Find
  thread, automatic status, operation and cargo on timeline cards.

## What we worked on

Paul asked for:

- **Remove update tracking.** In the follow-up questions he narrowed this to removing only the
  **Update History** log from Job information. He still wants **Last Update Sent** tracked.
- **Create image copies the image** to the clipboard.
- **Operational Comments auto-sizes** to its text, so long notes don't need the box dragged
  open.
- **Improvement ideas:** he asked me to question him about what else the app needs. "So far it
  works pretty well." After V.2.7.0 was built he said "not yet" to pushing and asked for a second
  round of questions, then said **"Build them"** for the five agreed items.

## What we decided and why

### First round of questions (V.2.7.0)

| Question | Answer | Result |
|---|---|---|
| Remove the Update History log too? | Remove the section; keep tracking Last Update Sent | Log gone from the editor and the image; `lastSent`, sent-ago and OVERDUE stay |
| One "Create & email" button? | Keep two buttons | Create image now copies; Open email unchanged (it also copies) |
| How are movement times entered? | Later, from notes | No "Now" stamp buttons on time fields |
| Flag a % difference past tolerance? | No | Not built |
| Lose signal on the job? | No, signal is fine | No offline mode |
| Same comment phrases over and over? | Yes | **Quick phrases** built |
| Sync on every device? | Yes | No backup reminder needed |
| Volumes always barrels? | It varies | **Units picker** built |

- **Update History:** the stored `updateHistory` text stays on old jobs rather than being wiped,
  so nothing is lost and older devices still work. Nothing writes to it any more.
- **Clipboard:** the copy has to start inside the tap, so the image is handed over as a promise
  while it renders. Rejected: copying after the render finishes. Safari refuses that, and in
  Chrome a slow render can outlast the tap's permission window.
- **Comments sizing:** grows and shrinks with the text, minimum about four lines. It doesn't
  scroll inside, and there's no drag handle.
- **Quick phrases:**
  - A tap inserts the phrase on its own line, at the cursor if you've clicked into the box, else
    at the end.
  - + Save phrase saves the selected text, or asks for one.
  - The list is kept in Paul's order (↑ to move up) rather than alphabetical, so the most-used
    can sit first.
  - Stored and synced like saved clients (meta doc `phrases`).
- **Units:**
  - Choices: blank, BBLS, GALS, MT, LT, M3. The default is blank, so old jobs print unchanged and
    a wrong unit never goes to a client by default.
  - Units is a parcel field: per job, or per parcel on multi-parcel jobs. A new parcel copies the
    last parcel's units.
  - Printed in the volume table heading and after the ETF and rate quantities. Not printed in the
    job info grid.

### Second round of questions (V.2.8.0)

- **Gathering data:** Paul collects times and figures from email text or **BV report PDFs**.
  - Built: an import that takes a dropped PDF or pasted text.
  - Where a field is already filled, a review list lets him pick ("Show and let me pick").
- **Barges:** he sometimes gets each barge's open / close quantities and adds them up by hand.
  - Built: per-barge rows, named from Barge(s), that total into arrival / departure.
  - Whether the table prints in the image is chosen per job.
- **Email:**
  - He rarely uses Open email. He searches Outlook and replies all to the last email, so the
    whole job stays in one thread.
  - He uses Outlook desktop, Outlook on the web and his phone, sometimes both Outlooks on the
    same computer.
  - **The app can't search his mailbox.** Outlook on the web has no documented search link (only
    compose deep links). Mailbox access needs a Microsoft 365 app registration or connector, and
    BV IT won't approve one. Sending through Microsoft 365 was dropped for the same reason.
  - Built: **Find thread**, which copies the REF# to paste into Outlook search. The reply body is
    just the image.
- **Status:** changes automatically ("Commenced and Completed").
  - Commenced or Hose on moves a 1.x or blank status to 0.0 Working.
  - Completed or Hose off moves 1.x or 0.0 to 2.0 Completed, and only once every parcel is done.
  - Anything at 2.0 or later is never changed.
- **Timeline cards:** add operation and cargo.
- **Left as is:**
  - One suspend / resume is enough (no delay log).
  - Completed jobs are deleted (no archive).
  - The 12 h / 16 h overdue timing is fine.

### Import design choices

- **pdf.js 3.11.174 from cdnjs, loaded on first use only.** Rejected: bundling it (the app is
  one file) and a server-side reader (the PDF would leave the device).
- **Text is rebuilt line by line** from the PDF's text items (grouped by height, read left to
  right). BV reports have a real text layer, so no OCR. Scanned PDFs get a "no text" message.
- **Event wording maps to fields by regex, first match wins.** Inspector notified / arrived /
  onboard and Commenced / Completed Inspection go to the initial boxes before Commenced
  operations and to the (F) boxes after it.
  - Most fields take the first match.
  - Completed, Hose off, Shore tank closed, Released and the (F) boxes take the last match.
- **Fallbacks:**
  - With no "Commenced loading / discharging" line, Commenced Line Displacement counts as
    Commenced.
  - With no Docked / All fast line, First line ashore counts as Docked.
- **The Time Log section is read on its own** (from its title to the page break), so lines from
  Shore Tank Measurements or the Key Meeting box don't become events.
- **Figures:**
  - TCV is used for arrival, departure and shore.
  - VEF is filled only when it isn't 1.0000 and is the same on every vessel row.
  - Per-barge rows are offered only for 2+ vessels; a single vessel fills arrival / departure
    directly.
- **The review list** shows only values that differ from the job.
  - Empty fields are ticked; filled ones that differ are unticked.
  - Unrecognised lines with a time can be sent to any time box or a custom time.

## What changed

All in `index.html`.

**V.2.7.0:**

- **Update History removed:**
  - the `#updHistWrap` HTML and CSS
  - `stampHistory`, `renderUpdHist`, `startUpdHistEdit` and the column helpers
  - `state.histArmed`, `DOC_TITLES.history`, the image section and the help bullet
  - `markSent()` now only stamps `lastSent`
- **Clipboard:** `generateImage()` starts `navigator.clipboard.write` with
  `ClipboardItem({"image/png": renderPromise})` before awaiting the render. The toast says
  whether it copied.
- **Comments:** textarea class `tall` → `fit` (autosized). It re-fits when a section opens or the
  width changes.
- **Quick phrases:**
  - `phrases`, `persistPhrases` and `persistPhrasesLocal`
  - a Firebase listener `fb.unsubPhrases`
  - `renderPhraseChips`, `insertPhrase`, `savePhraseFromComments` and `renderPhraseOverlay`
  - the `#phraseOverlay` HTML
- **Units:**
  - `QTY_UNITS`, plus `qtyUnit` in `JOB_FIELDS` and `PARCEL_FIELDS`
  - `migrate()` sets `""`, and `addParcel` copies the units
  - the helper `qu(j)`, used in the doc and calculator output
- **Layout:** `.grid1` is now `minmax(0,1fr)`.

**V.2.8.0:**

- **Import:**
  - `#importOverlay` HTML and `.impdrop` / `.imptbl` CSS
  - the 📄 Import report button in Job information (`renderBoatCtl`)
  - `loadPdfJs`, `pdfToText`, `findDateTime`, `fmtStamp`, `IMPORT_EVENTS`, `classifyEvent`,
    `timeLogLines` and `parseReport`
  - `openImport`, `importPdfFile`, `showImportReview` and `applyImport`
- **Per-barge figures:**
  - new key `bargeQty` (array of `{name, open, close}`), job-level and parcel-level (in
    `PARCEL_KEYSET`)
  - `migrate()` adds empty arrays; `removeParcel` promotes it
  - `bargeNames`, `bqSum`, `fmt2`, `applyBargeTotals`, `renderBargeQty` and `bargeChanged`, with
    `#bargeQtyBox` under the volume fields
  - the image table `docBargeHTML`, and the Preview toggle `incBargeQty` (shown only when a
    parcel has rows)
- **Find thread:**
  - `findThread(em)`
  - the `.eb-find` button in each email block header
  - `#threadRow` / `#pvFind` on the Preview page
- **Automatic status:** `STATUS_TIME_KEYS` and `autoStatus(j)`, called from the time-field
  change handler and after an import.
- **Timeline cards:** line 2 starts with `jobOpsCargo(j)`.
- **Docs:**
  - `APP_VERSION` V.2.8.0
  - help sections 1 (auto status, timeline), 2 (Import report), 3 and 9 (Find thread), 5
    (per-barge)
  - `HANDOFF.md` and this note

## Testing done (browser pane, local server)

**V.2.7.0:**

- **Update History:** gone from the editor and the image. An old job keeps its text, and
  `markSent` still stamps.
- **Comments:** 14 lines grew the box to 348px, and it shrank back to 96px. Fits on a phone.
- **Phrases:**
  - save from a selection or by typing
  - insert at the end and mid-text, each on its own line
  - move up, edit and delete
  - persisted across a reload
  - fits on a phone
- **Units:** MT prints in the image and the calculators. Multi-parcel units work per parcel, and
  an old job shows no unit.
- **Clipboard:** the pane denies clipboard writes, so this was instrumented instead. The write
  starts inside the click, and a stubbed clipboard got the real 114 KB PNG.

**V.2.8.0:**

- **Parser, run on 11 sample BV reports** (Paul's `Downloads\Example Jobs Logo`, read locally
  only):
  - All 11 read. Each gave 13–24 movement times, Job#, operation, cargo and the figures.
  - Barge tows gave per-barge rows; ships gave arrival / departure with the VEF.
  - S/T came from all three wordings seen: "S/T 101", "ST 101" and "shore tank 101".
  - Delay-table lines that hold stop and resume on one line split into Suspend + Resumed.
- **Import flow:**
  - A two-barge discharge into an empty job: 25 values applied, the per-barge table filled,
    arrival / departure locked to its totals, and the rate quantity followed.
  - The status went to 2.0 Completed, and an unmatched line was sent to a custom time.
- **Pasted text:** email-style "M/D/YY HHMM" text gave Arrived, Docked, Hose on and Commenced.
  An unmatched line was assigned to Suspend, and the status went to 0.0 Working.
- **Review list:** filled fields that differ were unticked; a single-vessel report offered no
  per-barge rows.
- **Per-barge by hand:**
  - rows from "BG 101 / BG 102 / BG 103", live totals, "⚠ incomplete", delete row
  - the image table with a Total row; the Preview checkbox hides and shows it
- **Automatic status:**
  - Pending → Working on Commenced, then Completed on Completed
  - a job at 3.0 left alone
  - multi-parcel waits for every parcel
- **Find thread:** copies "REF# 1234" with the Outlook toast. An email with no ref says to
  add one.
- **Timeline:** cards read e.g. "DISCH ULSD · USXXX-26-00001 - 6/12/26 0800", and
  "LOAD ULSD / HS VTB" for two parcels.
- **Phone (375px):** the per-barge table and the review list fit the card.
- **No console errors.**
- **Cleanup:** test data cleared (IndexedDB and `bv_*` localStorage). The sample PDFs, copied for
  testing into the git-excluded `.claude/testpdf/`, were deleted.

## Problems and gotchas

- **The browser pane blocks clipboard writes** and **doesn't support `prompt()`**. Stub both
  when testing.
- **`focus()` from a script** in a background pane doesn't fire the focus event. Phrase insert
  also checks `document.activeElement`.
- **Phone layout:**
  - a long phrase button widened the `1fr` grid column (fixed with `minmax(0,1fr)`)
  - the per-barge inputs were too narrow (the per-row Diff column now hides under 560px)
  - the review table overflowed (fixed with `table-layout:fixed` and wrapping)
- **Report parsing:**
  - The contents page lists "Time Log Report 3". The section title is matched only at the end of
    a line, and on some reports it shares a line with "Job #: …".
  - Lines from later pages (shore tank measurements, the key meeting box) carry date-times. The
    Time Log section therefore stops at the page break.
  - "Commenced Cargo hose connection" and "Commenced Cargo arm disconnection" are not the
    connect / disconnect times; the regexes skip "commenc".
- **IndexedDB cleanup:** `deleteDatabase` is blocked while the app page holds the database open.
  Navigate the tab to another page on the same origin (e.g. `/.claude/`), then delete.
- **`index.html` has CRLF line endings:** the Python edit scripts normalise to LF and write CRLF
  back.

## Open questions and loose ends

- The real clipboard copy on Paul's phone and desktop browsers.
- Firestore rules may need `meta/phrases` allowed if phrases don't sync.
- **Import on real reports from Paul's devices:** the drop zone, the PDF reader loading from
  cdnjs on the work network, and phone PDF picking.
- **Report formats beyond the 11 samples:** other BV offices or templates may word events
  differently. Unmatched lines can still be assigned by hand.
- Should Units also print in the job info grid, or on the Job Board row? Not asked.
- From the earlier session: initial inspection shared vs per parcel; VEF per job.
