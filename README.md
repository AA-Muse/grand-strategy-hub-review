# Cuba v23 — Claude re-review package (NOT published)
Repo: https://github.com/AA-Muse/grand-strategy-hub-review (parent: upload, pin commit, verify tree)
Title 87 chars / thesis: close enough to squeeze, too large to control.
Basis: v22 package; this round changes ONE shot only. No PASS claimed.
Verdicts included: CLAUDE-VERDICT-V15..V20 plus
CLAUDE-VERDICT-V21-EARLIER-COMMIT.md (exact whole). That earlier-commit
verdict judged incomplete commit e5f25cbe (only 8 root files; frames/
states/clip still v20) — it is NOT a verdict on the complete v21 package
pinned fb7b2bffc67122400ec76eb7e11d53f428e21ed8, whose main-chat reply
paused on the free limit before any verdict. The v21 fb7 package is
superseded by v22/v23: its shot-20 item (province-border bands + dark
broken sea lines; use shot-23 DEM-only method, remove sea lines) was
applied as DEM-only land in v22 and sea lines removed in v23; shots
21/22/23 are unchanged from fb7.

What changed vs v22 (only shot 20; cmp verified):
- 29 of 30 frames-full byte-identical to v22; only
  frames-full/20-full-1920x1080.jpg differs.
- 87 of 90 animation-states byte-identical; only 20-start/mid/end differ.
- contact-sheet-clean-1-v23.jpg byte-identical content to v22 sheet 1;
  sheet 2 differs only in the shot 20 cell.
- VO, timings, headlines, labels, leader line, scale bar, thumbnail v3,
  title 87 / tags 485, honest distinct count 22, audio stream: identical.
Shot 20 sea lines removed: v22 land was already DEM ONLY (terrarium z10
SRTM-derived, CC0 proxy layer not used at all, same method as shot 23),
but dark broken arcs still showed in the sea (north of central Cuba,
south-west of eastern Cuba, east edge) from warped CC0 relief spill in
the base outside the NE coastline. V23 flattens the sea to the base
map's own clean navy gradient + faint graticule (row colours sampled
from the base itself, matching the other island shots), pastes the same
DEM land (incl. NE neighbour islands) under the same land mask, and
redraws the coastline outline. Labels unchanged: MOSTLY PLAIN, WESTERN
HILLS in the sea (-83.95,23.55) with leader to Sierra de los Organos
(-83.80,22.60, DEM 306 m), ESCAMBRAY, LOWLAND PLAIN, SIERRA MAESTRA;
terrain-tile/SRTM credit on screen, full required attribution in
metadata-v23.md description. Sampled evidence: GEOGRAPHY-CHECKS-v23.md.
Master: rendered ONCE from source frames/segments (no master decoded or
re-encoded; one libx264 crf22 encode, audio stream-copied identical to
v22). Shots 14/21/22 video keep the PASS-frame method (plate/marker write
on over the approved frame's own terrain). Master kept local
(build/full-v23/; size/md5/loudness in MANIFEST-v23.md). Review clip
cuba-review-v23.mp4 960x540.
Clip frames: clip-frames/ holds frames extracted from the ENCODED master
(not stills) — shots 14/20/21/22 at 0.8s and 3s, shot 20 near end — plus
clip-frames-sheet.jpg. Check shot 20 terrain/sea identical first frame
to last, labels writing on, no dark broken sea lines.
Listen item: machine check only; human listen-through still owed,
especially shot 19 splice. Audio is not cleared.
Open/not cleared: shot 25 named source (still unnamed, none invented),
S5/S6/S7 primaries + freeze recheck, Castro LOC rights/resolution, JFK
missile-map retrieval, B8/B9 freeze recheck, fuel share+bpd never together.
Next gates if PASS: ChatGPT thumbnail/retention/hooks, open licence/source
gates, human listen. Do not publish without gates.
