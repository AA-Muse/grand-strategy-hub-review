# Cuba v30 — fps + transition check (master build/full-v30/cuba-full-v30.mp4)

Basis: Claude v29 verdict (CLAUDE-VERDICT-V29-SVALBARD-V3-2026-12-24.md,
Cuba section, exact whole in package): native 30fps PASS, pain/dimming/
pill/end CTA PASS, TWO fixes — (1) 181.17s shot 21->22 hard cut although
timings declare an overlap, restore eased 0.6s crossfade; (2) shot 17
push-in leaves Playa Giron dot half off right edge, adjust zoom/centre
so dot stays fully inside. No PASS claimed for v30. Audio not listened
to / not cleared; human listen owed.

## Fix 1 — 21->22 crossfade restored
Root cause: assemble frame_at excluded shot 21 from the crossfade
(`seg["shot"] not in ("21",)`, legacy since v19) while timings declare
shot 22 starting 181.151s inside shot 21's span (173.861+8.490=182.351).
v30 removes the exclusion; 21->22 now uses the same eased (smoothstep)
0.6s crossfade as every other boundary, window 180.551-181.151s.
Evidence frames in package (full 1920x1080 from the v30 master):
transition-21-22-at-180.45-before.jpg (pure Sierra Maestra),
-180.70-early-blend, -180.85-mid-blend, -181.00-late-blend,
-181.30-after.jpg (Escambray).
Boundary jump check (mean abs luma diff between consecutive frames,
480x270, 180.40-181.50s): v29 max 44.23 (the hard cut) vs
v30 max 3.66 (spread across the 0.6s blend, no single jump).
v29 diffs: [0.29, 0.29, 0.28, 0.28, 0.29, 0.3, 0.29, 0.29, 0.29, 0.29, 0.28, 0.29, 0.29, 0.29, 0.28, 0.28, 0.27, 0.32, 0.27, 0.26, 0.26, 0.35, 44.23, 0.02, 0.04, 0.08, 0.13, 0.14, 0.15, 0.18, 0.21, 0.22]
v30 diffs: [0.28, 0.31, 0.29, 0.29, 0.54, 0.67, 1.99, 2.19, 2.51, 2.66, 3.66, 3.55, 3.65, 3.59, 3.63, 3.39, 3.47, 3.23, 2.2, 2.14, 1.76, 0.62, 0.4, 0.01, 0.05, 0.09, 0.17, 0.16, 0.18, 0.19, 0.23, 0.23]

## Fix 2 — shot 17 Playa Giron dot fully inside
Dot centre (1884,771), radius 15px + outline. v29 1.04 centre zoom put
the centre at x=1921 (half off the 1920 edge). v30: shot-17 push-in
capped 1.00->1.03 and right-anchored (crop window slides east as it
zooms, right edge fixed), so at full push-in the dot centre is
x=(1884-(1920-1920/1.03))*1.03=1882.9, right edge ~1900 — fully inside
with ~20px margin; headline plate box stays ~19px from the left edge.
All other shots keep the 1.00->1.04 centre push-in. Evidence:
shot17-end-at-152.55-dot-inside.jpg (last frame before the crossfade
into shot 19, near-maximum push-in).

## fps / duplicates / freeze (unchanged from v29 method)
ffprobe video stream: 1920x1080, r_frame_rate
30/1, avg_frame_rate 30/1, nb_frames
9240, duration 308.000s.
Review clip cuba-review-v30.mp4 960x540 r_frame_rate 30/1;
opening clip cuba-opening-v30.mp4 r_frame_rate 30/1.
Native 30fps continuous render from shot specs (assemble_v30.py), no
duplicated/interpolated frames. Decoded-frame check (framemd5):
9240 frames hashed, consecutive-duplicate runs: none.
freezedetect (n=-60dB, d=1s): no freeze >=1s detected.
Full decode: clean, no errors.
Loudness: master -14.06 LUFS / -2.60 dBTP, review
clip -14.06 LUFS / -2.60 dBTP (audio recipe/VO/music
identical to v29; timings unchanged, total 308.010s).

## Frames/states md5 vs v29
Both fixes are assemble-time motion; frame content is unchanged.
build_v30 regenerated all frames-full and animation-states; md5 vs the
review-repo-v28 copies (which v29 verified byte-identical to its own
regeneration, 30/30 and 90/90; the v29 package carries no frames, they
stay in repo as those copies): frames-full 30/30
byte-identical;
animation-states 90/90 byte-identical.
They are therefore not re-included in this changed-files package.
