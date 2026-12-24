# Svalbard review frames v6 — FIX round (24 Dec 2026)

Built applying Claude's Svalbard v5 verdict whole (FIX: 24 label,
15 seams, 19 layout; PASS untouched: 24 pill, 23, 10 mid, 16, 9, 12,
map count, hook clip).
Verdict: `../cuba-2026/reviews/CLAUDE-VERDICT-SVALBARD-V5-CUBA-PILL-2026-12-24.md`.
**No PASS claimed, nothing published, not sent to Claude/ChatGPT, not
uploaded anywhere.** For Claude re-judgement. Audio NOT cleared; Claude
listened to nothing; human listen owed.

## Contents
- `frames/` — 63 frames, all 1920×1080, start/mid/end states, 24 shots.
  54 frames byte-identical to v5 (SHA-256 compared); only shots 15, 19
  and 24 changed (9 frames). Everything Claude passed in v5 (24 pill,
  23, 10 mid, 16, 9, 12, map count, hook clip) is untouched.
- `contact-sheets/` — end states, all states, hook-clip sample frames.
- `hook-clip-v3.mp4` — carried byte-identical from v5 (Claude PASS:
  13.0 s, 1920×1080, 30 fps native, −14.2 LUFS, true peak −2.1 dBFS,
  pain ends 9.819 s, pill writes 0:10 held to 0:13).
- `script-v4.md`, `timings-hook-proof.md` — byte-identical from v5.
- `map-count-v6.md`, `image-licence-list-v10.md`,
  `PREVIOUS-LEARNINGS-PROOF.md` (updated after these fixes, per Claude),
  `frames-manifest.json`, `MANIFEST-VERIFICATION.md`.
- Builders: `../build_review_frames_v6.py` (copy-forward of v5; v5
  untouched), `../produce-sentinel-v6.py` (new; 15/19 bases),
  `../produce-sentinel-v5.py`, `../produce-kola16-v4.py`,
  `../produce-svalbard24-v4.py` (earlier methods, unchanged).

## Claude's 3 fixes — what changed, per item
1. **24 stray leader deleted.** The short leader below Edgeøya is gone
   entirely; "SVALBARD" label (centre 980, 585) and the PASS pill
   (y920, bottom 1024, credit bar top 1036) are unchanged. Verified
   visually on start/mid/end and a 200% label-area crop: no dash
   remains between the archipelago and the label.
2. **15 seams — mosaic route, not the photo option.** Cause measured:
   the two recorded scenes covering the frame (S2C_33XVH_20250831
   west, S2B_33XWH_20240802 east) overlap at base x≈464–760 (frame
   x≈557–912); the v5 feather alpha saturated inside the overlap, so
   the blend ramped only at each validity edge — Claude's two straight
   edges at x≈590 and x≈900 — and the v5 colour-mask fill left a
   jagged navy/green water boundary. v6 base
   (`produce-sentinel-v6.py`), Claude's instruction whole:
   - both scenes colour-matched to their midpoint before blending
     (per-channel mean/std on 178,141 overlap land pixels, snow
     excluded; east means 105.2/90.6/77.2, west 83.7/71.1/57.8,
     matched to 94.4/80.9/67.5);
   - smoothstep distance feather across the whole overlap, per row,
     so the blend ratio never saturates inside it;
   - water treated uniformly: every water pixel takes the same navy
     gradient (outside the dilated coastline polygon, plus
     colour-classified water connected to that sea, following the
     image coastline where the polygon is offset; isolated inland
     lakes/glaciers untouched; orange sediment/melt plain stays, as
     in v5).
   West framing, glacier detail, labels, plates, scale bar and credit
   unchanged. No straight edge at 200% zoom — verified on 200% crops
   at x≈590, x≈900 and the lower frame, read by the builder.
   Isolated gradient-navy components on land: 50 px total, largest
   19 px (v5: 166 px, largest 42 px); the larger navy-on-polygon-land
   count is sea-connected fjord water inside the offset polygon
   coastline, i.e. the uniform water itself, stated plainly.
   Claude's cleaner option (licence-verified Pyramiden town photo)
   was **not** used: shot 15 is a counted map view — 21 total, 20 if
   shot 24 is collapsed into the Kartverket family, the basis on
   which Claude passed the count; a photo would make it 20/19, below
   the ≥20 minimum on the collapsed count, and would drop the
   Billefjorden geography and scale bar the plates sit on. The mosaic
   fix removes the straight edges with the same scenes and no new
   licence.
3. **19 layout.** Leader shortened: (986, 65) → (1010, 81), ending
   above its label (label bbox x990–1654, y89–140), no longer running
   into the text. Plates moved left of the lane, reflowed narrower at
   the same font sizes (the old end plate was 1072 px wide and could
   not fit left of the lane at x≈1005): mid plate x56–733, end plate
   x56–648, lane x≈985–1007 fully visible top to bottom, same words.
   Both ends clear margin: base reframed centre 73.55°N → 73.27°N
   (same 2,150 km width, same Sentinel texture reprojected, vector
   land re-rendered, mainland-restored method kept) —
   Longyearbyen ring top margin 13 px; Harstad ring bottom y1021,
   15 px clear above the credit bar top (y1036), was cut by 13 px.
   Arrow, labels, scale bar and credit unchanged. Verified visually
   on start/mid/end and 200% top/bottom crops.

Then the proof doc was updated (`PREVIOUS-LEARNINGS-PROOF.md`).

## Still owed / honest gaps
- Human listen of hook VO (timing is silence-measured, not ear/ASR).
- Owner's yes on rendered base maps (3/20/21/22 family, 19/24 vector land).
- BY-SA share-alike decision (shots 2, 11, 14).
- Claude PASS, then ChatGPT thumbnail/retention/hooks gate.
- Shot 15 overlap zone is a colour-matched blend of the same two
  recorded scenes across dates (2024/2025), disclosed; shore sediment
  fringe (green/orange) remains where it is land-coloured, following
  the coast, not a straight edge.
- Shot 19/24 context land is flat vector land where satellite texture
  is absent; stated, not hidden.
