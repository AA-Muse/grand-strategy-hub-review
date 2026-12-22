# Cuba v21 — Claude re-review package (NOT published)
Repo: https://github.com/AA-Muse/grand-strategy-hub-review (parent: upload, pin commit, verify tree)
Title 87 chars / thesis: close enough to squeeze, too large to control.
Basis: Claude v20 FIX verdict whole (26 PASS / 4 FIX: 20, 21, 22, 23; 12 PASS),
exact text included (CLAUDE-VERDICT-V20.md; v15-v19 also included). No PASS claimed.
What changed vs v20 (only the FIX items; 28 frames + 84 animation states
byte-identical to v20 package, cmp verified — diffs are exactly frames 20/23
and states 20/23 start/mid/end; 21/22 frames+states identical, only their
video segments changed):
1. Shots 21+22 video (serious regression fixed): terrain identical first
   frame to last. Video built on the approved 1920x1080 PASS frame's own
   map — plate/marker rectangles inpainted from the PASS frame's surrounding
   pixels, exact plates/marker write on over that terrain, native 1920x1080.
   No regenerated/embossed base, no melt/crossfade into the PASS frame, no
   review-clip upscale. Motion reproduced: 1.4s plate write-on (left-to-right
   clip, same plate_frac steps), marker appears at the same step, 1.04 slow
   push after write-on, 0.6s crossfade in from shot 20, no 21->22 blend —
   the same timing/motion as every other shot and as the approved animation
   states. Not reproduced: the true terrain under the plates during
   write-on (unknowable from the PASS frame; inpainted from its own
   surrounding pixels, visible only inside label rectangles before each
   plate finishes writing). Checked as Claude prescribed: frames extracted
   from the encoded master at 0.8s and 3s into each shot, visually inspected
   and numerically diffed vs the PASS frame outside plate/marker rectangles
   (slow-push compensated) — numbers in MANIFEST-v21.md. Pre-encode state
   diffs outside plates are exactly 0.0. No sharpness-score claim.
2. Shot 20: "WESTERN HILLS" moved into the sea (-83.95,23.55) with a leader
   line + ring to Sierra de los Organos (-83.80,22.60, DEM 306 m); western
   relief strengthened at island scale by a stronger island-wide DEM rule
   (blend 0 at <=40 m to 0.95 at >=210 m, was 0 at <=80 to 0.88 at >=350;
   darker stops; hillshade gain 0.020). Flat plain (27 m) and western tip
   (11 m) unchanged pale, caption stays true, borders flat. Sampled evidence
   in GEOGRAPHY-CHECKS-v21.md. Terrain-tile/SRTM credit on screen.
3. Shot 23: province border layer removed entirely — land shaded from the
   DEM only, CC0 proxy layer not used on this shot; relief retained, plain
   pale, no tan bands across the plain (evidence GEOGRAPHY-CHECKS-v21.md).
   Terrain-tile/SRTM credit on screen for 20 and 23, and the full required
   attribution block in the description text (metadata-v21.md). Credit
   wording verified from the Tilezen joerd attribution document that the
   AWS Terrain Tiles registry page gives as its License.
   Soft border bands faintly on 21/22 stills: left byte-identical, as Claude
   directed (passed before, not failed now).
Kept identical: VO, timings, headlines, thumbnail v3, title 87 / tags 485,
honest distinct count 22, audio stream identical to v20. Duration 296.333s.
Master: rendered ONCE from source frames/segments (Claude v20 resubmit
note) — every frame rendered fresh from the 9-state sets, one libx264 crf22
encode, no master video decoded/re-encoded; audio stream-copied. Shot 14
video uses the same PASS-frame method as 21/22 (regenerated Platt raster
differs from the PASS frame; end state = PASS frame). All other regenerated
frames/states cmp-identical to the v20 package except 20/23. Master kept
local in workspace (build/full-v21/cuba-full-v21.mp4; size/md5/loudness in
MANIFEST-v21.md). Review clip cuba-review-v21.mp4 960x540, <24 MB.
Listen item: machine check only; no human ear was available; a human
listen-through of the whole clip, especially the shot 19 splice, is still
owed. Audio is not cleared.
Package: both clean contact sheets (15 cells each; sheet 1 byte-identical
to v20), frames-full/ (30, 1920x1080), animation-states/ (start/mid/end
x30), cuba-review-v21.mp4, timings-v21.json, metadata-v21.md,
map-plan-v21.md, script-v6.md, thumbnail, verdicts v15-v20, proof, geography
checks, manifest.
Open/not cleared: shot 25 named source (still unnamed, none invented),
S5/S6/S7 primaries + freeze recheck, Castro LOC rights/resolution, JFK
missile-map retrieval, B8/B9 freeze recheck, fuel share+bpd never together.
Next gates if PASS: ChatGPT thumbnail/retention, open licence/source gates,
human listen. Do not publish without gates.
