# Svalbard review frames v4 — FIX round (24 Dec 2026)

Built applying Claude's v29 verdict (Svalbard v3 FIX, 4 items) whole.
Verdict: `../cuba-2026/reviews/CLAUDE-VERDICT-V29-SVALBARD-V3-2026-12-24.md`.
**No PASS claimed, nothing published, not sent to Claude/ChatGPT, not
uploaded anywhere.** For Claude re-judgement.

## Contents
- `frames/` — 63 frames, all 1920×1080, start/mid/end states, 24 shots.
  48 frames byte-identical to v3; only shots 9, 10, 12, 15, 16, 24 changed
  (15 frames). Everything Claude passed in v3 (items 1, 2, 5, 6, 7, 9 map
  count, 10) is untouched.
- `contact-sheets/` — end states, all states, hook-clip sample frames.
- `hook-clip-v3.mp4` — carried unchanged from v3 (Claude PASS item 2:
  13.0 s, 1920×1080, 30 fps native, −14.2 LUFS, true peak −2.1 dBFS,
  pain ends 9.819 s, pill writes 0:10 held to 0:13).
- `script-v4.md`, `timings-hook-proof.md` — unchanged from v3.
- `map-count-v4.md`, `image-licence-list-v8.md`,
  `PREVIOUS-LEARNINGS-PROOF.md` (updated after these fixes, per item 12),
  `frames-manifest.json`, `MANIFEST-VERIFICATION.md`.
- Builders: `../build_review_frames_v4.py`, `../produce-kola16-v4.py`,
  `../produce-svalbard24-v4.py` (see item 1 note).

## Claude's 4 fixes — what changed, per item
1. **24 closing (worst/regression)** — rebuilt full-frame, no inset (the
   inset caused the straight rectangular land edges). New framing centre
   20°E 76.5°N, 3,400 km wide: FPZ outer ring px x643–1235, y58–797, so
   all of Svalbard and the whole zone are inside with margin (v3 cut both
   off the top); mainland Norway coast and the Kola coast are clearly in
   frame along the bottom, labelled MAINLAND NORWAY / RUSSIA (v3 had
   mainland as a sliver at the bottom edge, Kola out of frame). Land is
   rendered across the whole frame: Natural Earth + Kartverket vector land
   everywhere (the layer Claude passed on shot 3), with the Sentinel
   Svalbard texture (shot-1 base) reprojected and composited only inside
   the Kartverket land mask, so satellite coverage rectangles cannot show.
   Plates over open sea: "NORWAY OWNS SVALBARD." top-right over the Arctic
   Ocean east of the zone; contest plate bottom-right over the Barents
   Sea; subscribe pill bottom-left over the Norwegian Sea. Nothing covers
   the southern zone. Honest note: a fresh 3,400 km Sentinel mosaic was
   produced first (`produce-svalbard24-v4.py`, 441 tiles, coverage 0.647)
   but its coverage holes left rectangular tile edges on Greenland,
   Svalbard and the mainland, so it is **not** used as the base.
2. **16 Kola halos** — root cause: the seamless ocean colour-mask had
   matched dark inland lakes and replaced them with ocean gradient; v3
   then desaturated those blobs to slate, leaving the blue-grey halos.
   v4 base rebuilt from the original mosaic (`produce-kola16-v4.py`): sea
   fill applied **only outside the real coastline** (Natural Earth +
   Kartverket land mask dilated 4 px so the shoreline is never touched);
   land pixels byte-identical to the original (producer asserts max
   land-pixel change 0.0; land fraction 0.693, sea filled 0.307). No
   blue-blotch desaturation anywhere. Lakes are dark again with real
   shorelines.
3. **15 pure-white ice** — reframed west as Claude directed: crop of the
   2560×1440 base x0–1600, y200–1100 (16:9, no stretch). Pure-white
   (>242) fraction 29.6% of the full base → 3.5% in the new frame, and
   what remains is glacier tongues with detail. Pyramiden dot/label and
   Billefjorden label stay in frame; scale bar recomputed (59.4 km frame
   width). No new scene, no new licence needed. The blue-blotch
   desaturation was also removed here (same mask-bleed fault as 16).
4. **9, 10, 12 clipped fragments** — edge masks removed; crops reset in
   the whitespace between whole text lines and in the column gutter
   (line-band measured on the source pages), highlight box widened so it
   no longer slices the heading or last line. No fragments above the
   ARTICLE 1 / 2 / 3 / 9 headings; shot 10 mid now ends on the whole
   "…decree suitable" line (the next two lines' ascenders/descenders
   overlap, so no horizontal crop separates them — excerpt ends one whole
   line earlier instead of slicing a line).

## Still owed / honest gaps
- Human listen of hook VO (timing is silence-measured, not ear/ASR).
- Owner's yes on rendered base maps (3/20/21/22 family, 24 vector land).
- BY-SA share-alike decision (shots 2, 11, 14).
- Claude PASS, then ChatGPT thumbnail/retention/hooks gate.
- Shot 24: context land (Greenland, Novaya Zemlya, mainland, Kola) is
  flat vector land; only Svalbard carries satellite texture. Stated, not
  hidden. Map count sensitivity unchanged: 21, or 20 if 24 is collapsed
  into the Kartverket family (see `map-count-v4.md`).
- Shot 15: a faint mosaic seam remains around x≈610; small white glacier
  areas remain at the edges with detail (3.5% pure white).
