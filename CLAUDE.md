# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single self-contained file, [index.html](index.html) — a Hebrew, right-to-left (`dir="rtl"`) web app for managing "פקודים" (voters) and "מועמדים" (candidates) in a mock party-primary vote-counting scenario. All markup, CSS, and JavaScript live in that one file. There is no build system, package manager, dependencies (only Google Fonts over CDN), tests, or git repository.

## Running / developing

Open `index.html` directly in a browser (works over `file://` — the clipboard copy has an `execCommand` fallback for that context). There is nothing to build, install, or serve. To test a change, reload the page.

State persists to `localStorage` under the key `democrats-primary-sim:v1`. To reset while developing, use the "איפוס" (reset) button in the UI or clear that key in devtools.

## Architecture

Everything is inside one IIFE in the `<script>` block. The design is a small render-on-every-change loop, not a framework:

- **Single state object** `state = { candidates: [{id, name}], voters: [{id, name, selections:[candidateId]}] }`. `selections` holds candidate IDs a voter has picked.
- **Mutate → `commit()` → `render()`.** Every data operation (`addVoter`, `addSelection`, `deleteCandidate`, …) calls `commit()`, which calls `save()` (writes localStorage) then `render()`. `render()` rebuilds the header, voter list, and tally from scratch via `innerHTML`. There is no diffing and no direct DOM patching outside of `render()`.
- **Event delegation.** A single `document` click listener dispatches on `data-action` attributes (see the `switch` near the bottom). New interactive elements are wired by adding a `data-action` in the HTML string builders (`voterCardHTML`, `renderTally`, etc.), not by attaching listeners.
- **Derived values are recomputed, never stored:** `voteCount`, `computeTally` (sorts by votes desc, Hebrew locale tiebreak, with competition ranking for ties), `voterStatus`.
- **Business rule:** each voter must pick between `MIN` (6) and `MAX` (8) candidates. These two constants drive the badges, warnings, and the disabled state of the "add" button.
- **Overlays** (candidate picker `menu`, `confirmDialog` modal, `toast`) render into dedicated roots (`#menuRoot`, `#modalRoot`, dynamic `#toast`). The picker menu is fixed-positioned relative to its trigger button and re-anchored on scroll/resize; `syncMenu()` keeps it consistent after each render.
- **Export** (`buildExportText` / copy button) produces shareable plain text: each voter's name wrapped in `*asterisks*`, then one candidate per line.

## Conventions

- **All user-facing text is Hebrew.** Preserve RTL: the layout relies on CSS logical properties (`inline-size`, `margin-inline`, `inset-block-start`, …) rather than physical left/right — keep using them.
- **Always escape interpolated user text with `esc()`** when building HTML strings, since rendering is `innerHTML`-based. IDs come from `uid()` (crypto UUID with fallback) and are treated as safe.
- `load()` defensively validates/sanitizes persisted data (drops dangling selection IDs, clamps to `MAX`); keep it tolerant of malformed localStorage.
