# 2026-12-14 (3) — In-transit difference (V.2.9.0)

Third session of the day, right after V.2.8.0 (report import, per-barge figures) was pushed.

## What we worked on

Paul asked for an **In-transit Difference** section above Volume comparison and below Movement
times:

- set up like the Volume comparison difference
- figures can be entered per barge
- one per parcel
- labelled the way the app labels things now

His example from an email (values replaced here): cargo / barge, then loadport departure,
disport arrival, difference and %, with "Pending" for what isn't in yet:

```
GRADE / B-101
10,012.41 - Barge Departure Loadport
Pending - Barge Arrival Disport
Pending - In-transit Difference
Pending - % Difference
```

## What we decided and why

| Question | Answer | Result |
|---|---|---|
| Link one side to Volume comparison? | Link, but let me override | DISCH: disport arrival = Vsl/Bg arrival; LOAD: loadport departure = Vsl/Bg departure. Typing overrides; clearing links again |
| How to calculate? | Arrival − departure | A loss in transit is negative; % is of the loadport departure |
| Empty figures in the image? | "Pending" | In-transit only; Volume comparison keeps its dash |
| w/VEF column? | No | Both sides are vessel figures |
| Row labels? | Vsl/Bg + port | "Vsl/Bg Departure (Loadport)", "Vsl/Bg Arrival (Disport)", "In-transit Difference", "% Difference" |
| Per-barge in the image? | Barge table + totals | Like Volume comparison: Barge / Departure / Arrival / Difference / %, then the totals |
| Preview checkboxes? | Separate | "Per-barge in-transit" apart from "Per-barge figures" |
| Import from the other port's report? | Yes, in the review list | LOAD report on a DISCH job → loadport departure; DISCH report on a LOAD job → disport arrival |
| When does it print? | Switch per job | "Include in update" in the card and on Preview; off on new jobs; the first typed figure turns it on |
| Title? | "In-transit difference (unconfirmed)" | Matches "Volume comparison (unconfirmed)" |

- **The link is computed live, never stored.** A blank box shows the linked value as a grey
  italic placeholder. Rejected: copying the Volume figure into the in-transit field, which
  would go stale when the Volume figure is corrected.
- **Per-barge rows link by barge name** to the Volume comparison barge rows. They start from
  those names, else from Barge(s).
- **XFER and custom operations have no link:** both sides are typed.
- **Cross-port import offers only figures.** The other port's times, shore figure, Job# and
  so on aren't this job's.

## What changed

All in `index.html` (V.2.8.0 → V.2.9.0):

- **Data (new keys only):**
  - `itLoad`, `itDisp` (`TRANSIT_FIELDS`, in `PARCEL_KEYS`), `itBarge: [{name, load, disp}]`
    (in `PARCEL_KEYSET`)
  - job-level `incTransit`, `incItBarge`
  - `blankJob`, `blankParcel`, `pview`, `migrate` and `removeParcel` carry them
  - `FMT_DP` formats the two figures to 2 dp
- **Editor:**
  - a new card `#dsecTransit` with the parcel picker, the `#itRow` switch, the `#secTransit`
    fields, `#itBargeBox` and the `#transitCalc` table
  - collapsed unless it holds data or the switch is on
- **Functions:**
  - `transitLink`, `bargeKey`, `r2`, `itRowVals`, `computeTransit` and `transitAutoOn`
  - `renderTransit`, `renderItBarge` and `refreshTransit` (`refreshCalcs` calls it)
  - input / change listeners on `#itBargeBox`
- **Image:**
  - `docTransitHTML` and `DOC_TITLES.transit`
  - in `docOneHTML` and per parcel in `docMultiHTML`, before Volume comparison
- **Preview:** "In-transit difference" and "Per-barge in-transit" checkboxes before Volume
  comparison.
- **Import:** `showImportReview` detects a cross-port report and offers `itLoad` / `itDisp` and
  an `itBarge` item. `applyImport` merges those rows by name.
- **CSS:** `#itRow`, `#itBargeBox`, `input.lnk::placeholder`, `.calc td.pend`.
- **Help:** section 5 is now "In-transit difference and Volume comparison". Sections 2 and 9 are
  updated.
- **Docs:** `APP_VERSION` V.2.9.0, `HANDOFF.md`, this note.

## Testing done (browser pane, local server)

- **DISCH job:**
  - A typed Vsl/Bg arrival showed as the linked disport arrival.
  - Typing a loadport figure 12.41 higher turned the switch on and gave −12.41 and the right %.
  - Typing a disport figure overrode the link; clearing it linked again.
- **Per-barge:**
  - Rows started from the Volume comparison barges.
  - The disport side filled from those barges by name.
  - Typing loadports gave per-row and total differences.
  - The figure boxes locked to the totals, and "⚠ incomplete" showed while a row was missing.
- **Image:**
  - The section prints before Volume comparison with the per-barge table and totals.
  - The Per-barge in-transit checkbox hides the barge table.
- **Paul's example as a LOAD job:** the loadport figure linked from Vsl/Bg departure; disport,
  difference and % print "Pending".
- **Two parcels** (LOAD + DISCH): each has its own figures and its own section in the image.
- **New job:** the Preview checkbox is off and nothing prints.
- **An old job without the new keys:** migrates, opens with the card closed and doesn't print.
- **Import:**
  - A LOAD sample report on a DISCH job offered only the departure total and per-barge
    departures, merged into the existing barge rows by name; no times were imported.
  - A DISCH report on a LOAD job filled the disport arrival.
- **Phone (375px):** the card fits; no clipped inputs.
- **No console errors.**
- **Cleanup:** test data cleared. Two sample reports, copied into the git-excluded
  `.claude/testpdf/` for the import test, were deleted.

## Problems and gotchas

- **Keeping focus while typing:** `refreshTransit` updates values, placeholders and totals in
  place. Re-rendering the card on every keystroke would lose the cursor.
- **Floating-point noise:** differences are rounded to 2 dp (`r2`) before printing, so a zero
  difference can't show as "-0.00".

## v3.0 idea: every job's boats on one map (researched, then tabled)

After V.2.9.0 was built, Paul asked for one big map on the Job Board showing the boats from all
jobs. He doesn't want VesselFinder's fleet view or a paid API. Nothing was built; he tabled it.

**What doesn't work:**

- **VesselFinder embed:**
  - It shows one boat, an area, or a fleet saved in a VesselFinder account.
  - Tested live: a list of boats loads no boat; a repeated boat setting keeps the last one.
  - Its terms forbid systematic collection and reverse engineering.
- **Reading the position out of our VesselFinder map:**
  - The browser blocks a page from reading inside another site's frame (SecurityError).
  - The map posts no messages to the parent page.
  - The position comes from VesselFinder's private endpoints, called from a background worker.
    Calling those ourselves is what their terms forbid.
- **MarineTraffic embed:**
  - It shows one boat, an area or an account fleet. A comma list loads no boat; a repeated
    setting keeps the last one.
  - Its "custom embed" needs a business account code.
  - Kpler's consumer terms are personal use only.
- **MyShipTracking embed:** it has an MMSI setting and an account-fleet setting. A list or a
  repeated boat setting gave a server error, then every test load failed.
- **aiscast embed** (Open Waters, takes an MMSI list): GitHub issue #94 is open and blocked;
  nothing is built.
- **aisstream.io:** shuts down 31 Dec 2026, sign-ups are closed, and it refuses browser
  connections.
- **AISHub:** you only get access if you feed it data from your own receiver.

**What works technically: the Open Waters AIS API:**

- **What it does:** `GET https://ais.openwaters.io/v1/vessels?mmsi=A,B,C` returns GeoJSON last-known
  positions, speed and a `seen` time. A browser page can call it with no key.
- **Limits:** up to 10 MMSIs per request and 20 list queries a minute without a token.
- **Coverage:** good around Houston / Galveston, mostly from AISHub, with positions minutes old.
- **Catch:** anonymous and personal access are free for **non-commercial use only**.
  - Their pricing page lists "a company's internal tool" as a case to ask them about
    (hello@openwaters.io).
  - The Fleet plan is $49 a month, for 500 vessels, with a 30-day trial.
  - Running a receiver that delivers 1,000 new messages a day gives free commercial use.
    Houston is already well covered, so that may be hard to reach.
- **IMO lookups** need a paid or contributor token. Jobs whose VesselFinder link holds only an IMO
  would need the MMSI.
- **Credit:** the map would need an AISHub credit line.

**Options offered when it comes back:**

1. Our own Leaflet + OpenStreetMap map on the Job Board, with each job pinned at its terminal
   (coloured by status; tap to open the job's VesselFinder map). Each port / terminal location is
   saved once in the Ports list. Free, with no terms issue.
2. The same map with live boat dots from Open Waters, once they confirm Paul's use qualifies for
   the free tier.

## Open questions and loose ends

- Paul to try it on a live job, including a cross-port import.
- Should a gain in transit print with a "+"? Not asked; it prints unsigned now.
- The link uses the parcel's Operation. A job with a blank or custom operation has no link.
- The Job Board boat map is tabled (see above).
