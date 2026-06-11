# TALON — Basketball Video Analysis POC

A proof-of-concept UI for **TALON**, a match-vision tool that extracts box-score
stats from broadcast basketball video (via scoreboard OCR) and validates them
against official EuroLeague stats. Built around **Dubai Basketball's 2025–26
EuroLeague season**.

This repo is the **front-end prototype only** — five interactive screens with
realistic mock data. There is no backend; the processing pipeline is simulated
in the browser.

---

## Quick start

### Just run it
Open **`talon.html`** in any modern browser (Chrome / Safari / Edge). It is a
single self-contained file — no build step, no server, works offline.

```
open talon.html          # macOS
start talon.html         # Windows
```

### Or serve it
```
npx serve .
# then open the printed localhost URL and click talon.html
```

---

## What's inside

```
talon-repo/
├── talon.html                  # ← runnable single-file build (open this)
├── src/
│   ├── TALON.dc.html           # editable source (template + logic)
│   └── support.js              # runtime that renders the source
├── docs/
│   ├── implementation-brief.md # original product/engineering brief
│   └── screenshot-report.png   # reference screenshot of the Report page
└── README.md
```

### `talon.html` vs `src/`
- **`talon.html`** is the compiled, dependency-free build. Ship this / demo this.
- **`src/TALON.dc.html`** is the working source. It pairs a markup **template**
  with a JavaScript **logic class** (`class Component`), rendered by
  `src/support.js`. Edit here if you want to change the prototype, then
  re-bundle into a new `talon.html`.

To preview the source directly, serve the `src/` folder and open
`TALON.dc.html` (it loads `support.js` from the same directory).

---

## The five screens

| # | Screen | What it shows |
|---|--------|---------------|
| 1 | **Match List** | All analyzed matches with status, accuracy, confidence |
| 2 | **New Analysis** | 4-step wizard: video source → official stats → scoreboard → review |
| 3 | **Scoreboard Calibration** | Drag/resize a crop box over the scoreboard; live OCR readout |
| 4 | **Processing** | Simulated pipeline (download → frames → OCR → events → compare → report) |
| 5 | **Analysis Report** | Hero screen: accuracy cards, official-vs-video comparison table, score-differential timeline, OCR-confidence chart, review flags, Phase 2 readiness |

Navigate via the left sidebar.

---

## Design system

- **Theme:** light "broadcast" — warm paper canvas, white cards, soft shadows
- **Accent:** Dubai BC bronze / sand (`#9A6A30` / `#C9A063`) + near-black ink
- **Type:** Schibsted Grotesk; tabular numerals reserved for stat tables
- **Status colors:** green = high confidence, amber = review, red = flagged

## Known limitations / next steps

- **Team logos** are placeholder colored monograms (DUB, MIL, …). Real club
  logos are trademarked and were not bundled — drop in licensed files and wire
  them into the report header, match list, and sidebar.
- All match rows currently open the same example report (Dubai 99–92 EA7 Milan).
- Mock data only; no real video ingestion, OCR, or stat extraction yet.

See `docs/implementation-brief.md` for the full intended scope.
