# Cuba v19 — Claude re-review package (NOT published)
Repo: https://github.com/AA-Muse/grand-strategy-hub-review (parent: upload, pin commit, verify tree)
Title 87 chars / thesis: close enough to squeeze, too large to control.
Basis: Claude v18 FIX verdict whole (25 PASS / 5 FIX: 12, 15, 17, 20, 23), exact
text included (CLAUDE-VERDICT-V18.md; v15/v16/v17 also included). No PASS claimed.
What changed vs v18 (only the 5 FIX shots; 25 PASS frames + animation states
byte-identical to v18 repo commit 86bc9b2, md5/cmp verified):
1. Shot 12: Havana dot+label moved east to the 1855 map's own "PORT OF HAVANA"
   lettering (source px 1095,1085; v18 dot was at Mariel, ~40 km west). Dashed
   route pushed north into open sea. Crop widened so the WHOLE island is truly
   in frame incl. the southern coast of eastern Cuba and its lettering.
2. Shot 15: label exactly "28 km land border (line approximate)".
3. Shot 17: arrow from south open water INTO Bahia de Cochinos to Playa Giron
   on the eastern shore (~22.06N 81.03W from Sentinel crop coordinates; town
   at lower right). Playa Larga (~22.28N) is north of the crop top (22.26N),
   so not marked. BAY OF PIGS plate over bay water; caption whole.
4. Shots 20+23: western hills shaded clearly higher ground at both scales
   (CC0 source elevation pattern amplified in the west only; thin-line
   elevation median-capped so province borders stay flat). 20 WESTERN HILLS
   label on shaded ground; 23 hills visible around the marker.
Kept identical: VO incl. re-recorded s19, timings, headlines, thumbnail v3,
title 87 / tags 485, honest distinct count 22, audio stream-copied from v18
final (-14.21 LUFS / -2.17 dBTP measured on v19 clip).
Listen item: no human ear was available to the builder. Machine check done:
Vosk small-en STT of build/vo-v6/s19.mp3 alone transcribes "eighteen months
later soviet nuclear missiles in western and central cuba brought the world to
the edge..." — the s19 splice line is correct. STT of the full music mix failed
(only fragments), silence detection found no gap >0.7s at -42dB. A human
listen-through of the whole clip, especially the shot 19 splice, is still owed.
Package: both clean contact sheets (15 cells each), frames-full/ (30,
1920x1080), animation-states/ (start/mid/end x30), cuba-review-v19.mp4
(960x540, final audio, <24 MB), timings-v19.json, metadata-v19.md,
map-plan-v19.md, script-v6.md, thumbnail, verdicts v15-v18, proof, geography
checks, manifest. Full 1080p master kept local (path/size/md5/loudness in
MANIFEST-v19.md; workspace quota tight, master in /tmp — parent copy promptly).
Build notes (flagged, not hidden): workspace build_v18.py was a draft missing
the shipped relief/label patches. Shot 08 label patch reproduced exactly
(FLORIDA KEYS at -81.78,24.55, frame byte-identical). Shots 21/22 shipped
relief could not be reproduced from the draft, so their video segments are
spliced from the v18 review clip upscaled to 1080p (frames/states in this
package are the v18 copies byte-identical; master is softer for those ~11s).
Shot 14 segment re-rendered from the same Platt p.897 page with pypdfium2
(gs absent; text-asserted clauses I-III; package frame/states are v18 copies).
Open/not cleared: shot 25 named source (still unnamed, none invented),
S5/S6/S7 primaries + freeze recheck, Castro LOC rights/resolution, JFK
missile-map retrieval, B8/B9 freeze recheck, fuel share+bpd never together.
