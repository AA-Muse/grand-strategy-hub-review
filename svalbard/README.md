# Svalbard review frames v5 — FIX round (24 Dec 2026)

Built applying Claude's v30 verdict (Svalbard v4 FIX, 5 items) whole.
Verdict: `../cuba-2026/reviews/CLAUDE-VERDICT-V30-SVALBARD-V4-2026-12-24.md`.
**No PASS claimed, nothing published, not sent to Claude/ChatGPT, not
uploaded anywhere.** For Claude re-judgement. Audio NOT cleared; Claude
listened to nothing; human listen owed.

## Contents
- `frames/` — 63 frames, all 1920×1080, start/mid/end states, 24 shots.
  50 frames byte-identical to v4; only shots 10, 15, 19, 23, 24 changed
  (13 frames). Everything Claude passed in v4 (shot 16 sea mask, 9 and 12
  crops, map count 21/20, hook clip) is untouched.
- `contact-sheets/` — end states, all states, hook-clip sample frames.
- `hook-clip-v3.mp4` — carried unchanged from v4 (Claude PASS: 13.0 s,
  1920×1080, 30 fps native, −14.2 LUFS, true peak −2.1 dBFS, pain ends
  9.819 s, pill writes 0:10 held to 0:13).
- `script-v4.md`, `timings-hook-proof.md` — unchanged from v4.
- `map-count-v5.md`, `image-licence-list-v9.md`,
  `PREVIOUS-LEARNINGS-PROOF.md` (updated after these fixes, per Claude),
  `frames-manifest.json`, `MANIFEST-VERIFICATION.md`.
- Builders: `../build_review_frames_v5.py`, `../produce-sentinel-v5.py`
  (new; 15/23/19 bases), `../produce-kola16-v4.py`,
  `../produce-svalbard24-v4.py` (shot 16/24 methods, unchanged).

## Claude's 5 fixes — what changed, per item
1. **24 label collision** — "SVALBARD" moved south of the archipelago to
   centre (980, 585), bbox x819–1141, y558–612: clear of the zone dash
   (east dash x≈1205 at that height) and of Bear Island/BARENTS SEA. The
   leader that struck through the S is replaced by a short leader from
   Edgeøya's south coast (1030, 525) to above the label (1060, 550),
   striking neither text nor dash. Verified visually on start/mid/end.
2. **24 pill/credit overlap** — subscribe pill lifted y946 → y920; pill
   bottom 1024, credit bar top 1036, 12 px clear. Scale bar (60, 860) and
   MAINLAND NORWAY label do not collide. Verified visually on end frame.
3. **15 navy blobs + seam + sharpening** — base rebuilt
   (`produce-sentinel-v5.py`): feather-blended re-mosaic of the exact
   recorded scenes (only S2B_33XWH_20240802 + S2C_33XVH_20250831 cover the
   frame; coverage 1.000), so the hard x=512 tile seam is removed at
   source — gain/interpolation/mirror/inpaint tests all left a line,
   streaks, symmetry or a blur strip and were rejected. Sea fill then
   applied only outside the real coastline (same Natural Earth +
   Kartverket mask, dilated 4 px, as shot 16), keeping the green fjord
   water; the fill never touches land (producer asserts max change 0.0).
   Gradient-navy pixels on land interior: 82,859 (v4) → 170. Sharpening
   eased UnsharpMask radius 9/70% → radius 4/35%. West framing kept;
   pure-white in crop 3.7% (glacier detail). No navy blobs on
   mountainsides, no seam, verified visually.
4. **23 navy patches + every Sentinel scene checked** — 23 base rebuilt
   the same way (feather re-mosaic of its exact recorded scenes; 5 cover
   the frame; its hard-pasted mosaic had the same tile-seam defect class
   on land) + coastline-only sea fill (bright sea cloud at the left edge
   also filled, as in v4). Gradient-navy on land interior: 67,197 → 85.
   Every Sentinel scene checked visually and by the same pixel measure
   (gradient-navy px on land interior):
   - **1** (archipelago): 116 px (0.003% of frame), visually clean,
     landmask mode — unchanged.
   - **15**: 82,859 → 170 — fixed (item 3).
   - **16** (Kola): Claude PASS, untouched. 1,500 px are dark lakes
     coincidentally near the gradient colour (navy-range count 10 px);
     shorelines intact.
   - **19** (cable): **defect found and fixed.** The seamless base was
     landmask mode, but mainland land east/south of texture coverage was
     painted sea-navy (275,284 px, 7.47% of frame) — the mainland was
     missing. v5 base renders Natural Earth + Kartverket vector land
     across the whole frame (shot-24 method) with the Sentinel texture
     composited only inside the land mask where it is real land texture;
     navy-on-land 275,284 → 9,759 (residual is dark mainland texture near
     the gradient colour + the feather zone). Arrow, labels, plates and
     scale bar unchanged; credit now adds the land credit. Greenland
     coast (top-left) and Jan Mayen now show as real land.
   - **23**: 67,197 → 85 — fixed.
   - **24**: vector land everywhere + Sentinel texture only inside the
     Kartverket land mask (v4, Claude: much better); no navy blobs;
     only the label/pill changed.
   Shots 5/17 (NASA Blue Marble) and 13 (NASA ASTER) are not Sentinel
   scenes; unchanged.
5. **10 mid crop** — Article 2 crop bottom 0.2638 → 0.2321 of page
   height, ending in the whitespace gap after "territorial waters."
   (line band y732–764 of 3404; next paragraph starts y817; crop bottom
   y790). The highlight box no longer cuts the last line and no text
   stops mid-sentence. Start state uses the same crop (same scene);
   Article 3 end frame byte-identical to v4. Verified visually.

Then the proof doc was updated (`PREVIOUS-LEARNINGS-PROOF.md`).

## Still owed / honest gaps
- Human listen of hook VO (timing is silence-measured, not ear/ASR).
- Owner's yes on rendered base maps (3/20/21/22 family, 19/24 vector land).
- BY-SA share-alike decision (shots 2, 11, 14).
- Claude PASS, then ChatGPT thumbnail/retention/hooks gate.
- Shot 19/24 context land is flat vector land where satellite texture is
  absent; stated, not hidden. Shot 19's texture-to-vector transition on
  the mainland is feathered but still faintly visible.
- Shot 15/23 land is a feather blend of the same recorded scenes across
  tile overlaps (different dates), so overlap zones are a blend, not a
  single-date image. Same scenes, years and credit as before.
