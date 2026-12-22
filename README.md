# Cuba v18 — Claude re-review package (NOT published)
Repo: https://github.com/AA-Muse/grand-strategy-hub-review (parent: upload, pin commit, verify tree)
Title 87 chars / thesis: close enough to squeeze, too large to control.
Basis: Claude v17 FIX verdict whole (17 PASS / 13 FIX), exact text included
(CLAUDE-VERDICT-V17.md; v15/v16 also included). No PASS claimed — Claude judges.
What changed vs v17 (resubmit list, item by item):
1. Shot 14: correct Platt page restored (Statutes p.897 = PDF page 3, clauses I-III
   on screen). Cause of v17 regression: build rendered the 16-page PDF with no page
   selection and shipped page 1 (p.895). Guard now: page 3 only + OCR assert of
   clause text, build fails otherwise.
2. Straits lane 07a/08/11 rerouted north between Florida and Bahamas through
   24.0N 81.0W, 24.5N 80.1W, 25.7N 79.7W toward 27.0N 79.8W (07a frame cuts route:
   lane ends at top edge heading north). No lane on Great Bahama Bank.
   WINDWARD PASSAGE label on 11 moved off its lane. Checks: GEOGRAPHY-CHECKS-v18.md.
3. Shot 12: whole island in frame, north coast unsliced, dashed treasure route in
   the sea north of the coast past the Havana dot, home north-east; not across
   western Cuba, not along crop edge or the 1855 date. Havana dot visible.
4. Shot 15: 28 km land border drawn as dashed perimeter around the lease/base area,
   labelled "28 km land border" with leader; brightness kept.
5. Shot 17: arrow from the south by open water into the bay; caption whole
   (two lines, clear of arrow); Sentinel credit moved top-right.
6. Shots 24/25a: headlines moved top-right; lane arrowhead fully visible.
7. Shots 20-23: province/tint borders flattened (median-capped elevation,
   hillshade faded on lowland); relief ranges still read, softer than v17.
8. Shot 19 VO re-recorded: "Soviet nuclear missiles in western and central Cuba"
   (same Magnus voice, speed 88, whole segment; +0.682s, later segments shifted).
   Script record updated: script-v6.md (one line changed).
9. Listen-through/timing check + changed-shot clip samples: see
   PREVIOUS-LEARNINGS-PROOF.md (measured timings; no speech-recognition transcript
   was available, timing verified from VO segment files + silence detection).
Kept: all v17 PASS shots byte-identical frames (01-07,09,10,13,16,18,19 picture,
25-28 verified by md5 vs v17), ChatGPT headlines 03/07a/12 exact text, thumbnail v3,
title 87 / tags 485, honest distinct count 22.
Package: both clean contact sheets (15 cells each), frames-full/ (30, 1920x1080),
animation-states/ (start/mid/end x30), cuba-review-v18.mp4 (960x540, final audio,
<24 MB), timings-v18.json, metadata-v18.md, map-plan-v18.md, script-v6.md,
thumbnail, verdicts v15/v16/v17, proof, geography checks, manifest.
Full 1080p master kept local (path/size/md5/loudness in MANIFEST-v18.md;
workspace quota full, master + staged package in /tmp — parent copy promptly).
Open/not cleared: S5/S6/S7 primaries + freeze recheck, Castro LOC rights/resolution,
JFK missile-map retrieval, B8/B9 freeze recheck, fuel share+bpd never together.
Shot 25 source: STILL UNNAMED — sources-v5 S7 names no outlet/date beyond Jan 2026
for the Mexican suspension; no attribution invented. A named source must be in the
source file before upload (Claude v17).
