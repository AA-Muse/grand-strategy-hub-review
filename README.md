# Cuba v20 — Claude re-review package (NOT published)
Repo: https://github.com/AA-Muse/grand-strategy-hub-review (parent: upload, pin commit, verify tree)
Title 87 chars / thesis: close enough to squeeze, too large to control.
Basis: Claude v19 FIX verdict whole (25 PASS / 5 FIX: 12, 20, 21, 22, 23;
15+17 fixed in v19), exact text included (CLAUDE-VERDICT-V19.md; v15-v18 also
included). No PASS claimed.
What changed vs v19 (only the FIX items; 27 frames + 82 animation states
byte-identical to v19 package, cmp verified — diffs are exactly frames
12/20/23 and states 12-mid/end, 20/23 start/mid/end; 12-start identical):
1. Shot 12 (small): "treasure route home" plate moved below the dashed line,
   centre (1350,262) -> (1080,322), clear of arrowhead (tip ~1437,236) and
   dashes. Havana dot, open-sea route, whole island unchanged.
2. Shots 20+23: western-window boost removed; shading by real elevation
   (AWS Terrain Tiles terrarium z10 DEM, SRTM-derived). Tint/hillshade only
   where DEM >80 m, full at >=350 m, no geographic window. Guaniguanico
   range (Organos + Rosario) raised/tan, southern plain and western tip
   pale/flat, province borders flat (DEM has no borders). WESTERN HILLS
   label centre on the range both shots (20: -83.55,22.70, DEM 249 m;
   23: -82.98,22.83, DEM 343 m, was on the plain at -83.25,22.42, DEM 10 m).
   Sampled DEM/pixel evidence in GEOGRAPHY-CHECKS-v20.md. Note: the same
   DEM rule also deepens Escambray/Sierra Maestra shading on 20 (real
   elevation, island-wide rule, not a west-only window).
3. Shots 21+22 video only: native 1920x1080, no review-clip upscale.
   Recreated from regenerated 1080p base + exact plate/marker write-on,
   eased into the PASS 1920x1080 package frame (end state = PASS frame);
   frames/states in package byte-identical to v19. Sharpness (Laplacian
   variance, master frame): 21 v19 235.6 -> v20 755.5; 22 v19 234.7 ->
   v20 753.4; neighbours 20: 1118.9, 23: 808.8. Provenance in MANIFEST.
Kept identical: VO, timings, headlines, thumbnail v3, title 87 / tags 485,
honest distinct count 22, audio stream identical to v19 (stream md5
a2884230381b2177e3f1b2b43dba154f), -14.21 LUFS / -2.17 dBTP measured on
v20 review clip. Duration 296.333s, same as v19.
Listen item: machine check only (v19: Vosk STT of s19 VO file correct,
full-mix STT failed over music, no silence gap >0.7s). No human ear was
available; a human listen-through of the whole clip, especially the shot 19
splice, is still owed. Audio is not cleared.
Package: both clean contact sheets (15 cells each), frames-full/ (30,
1920x1080), animation-states/ (start/mid/end x30), cuba-review-v20.mp4
(960x540, final audio, <24 MB), timings-v20.json, metadata-v20.md,
map-plan-v20.md, script-v6.md, thumbnail, verdicts v15-v19, proof, geography
checks, manifest. Full 1080p master kept local in workspace
(build/full-v20/cuba-full-v20.mp4; path/size/md5 in MANIFEST-v20.md).
Build notes (flagged, not hidden): master assembled by replacing only the
affected windows (11->12->13 and 19->20->21->22->23->24 crossfades) in the
v19 1080p master with native-1080p rendered frames, same motion/timings,
then one libx264 crf23 encode (workspace disk quota; v19 was crf22);
untouched segments are v19 master frames, audio stream-copied. Shot 14
segment therefore remains the v19 native-1080p segment; package frame/states
byte-identical. DEM tiles were deleted after build for disk quota
(refetchable: terrarium z10 x270-301 y443-455; mosaic method in
build/build_v20.py).
Open/not cleared: shot 25 named source (still unnamed, none invented),
S5/S6/S7 primaries + freeze recheck, Castro LOC rights/resolution, JFK
missile-map retrieval, B8/B9 freeze recheck, fuel share+bpd never together.
