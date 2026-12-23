# Svalbard — build-for-review frames v1 (NOT picture lock)

Claude v26 verdict (23 Dec 2026): "Yes, build the frames… no picture lock."
This package is that build, for Claude's next gate and the owner's
rendered-map confirmation. **Nothing published, no PASS claimed, not sent
to Claude in this pass.** Full video render not included (frames are the
deliverable; Cuba v27 has render priority).

## Contents
- `frames/` — 61 frames, 1920×1080, start/mid/end states where animated
  (text written on, Arrows D lanes drawn on, pill write + hold).
  24 shots: counted 20 distinct views (1,2,4,5,6,7,8,9,10,12,13,14,15,
  16,17,18,19,20,23,24) + margin backups 3,11,21,22 rendered.
- `contact-sheets/` — end-states sheet, all-states sheet, arrow zooms.
- `script-v3.md` — script with Claude v26 changes noted exact at top
  (#5 about 840 / about 1,300 km matched in voice and on screen;
  #8 no 1919 in voice/overlay; #6/#14 sentence match, #14 shows 2022).
- `../image-licence-list-v5.md` — sources, rights wording, credits,
  BY-SA share-alike flag for owner, rendered-map owner-yes flag.
- `timings-hook-proof.md` — hook pain ends 9.819s (measured), pill at
  0:10 held, end CTA, shot slots.
- `frames-manifest.json` — every frame file, shot, state, sentence,
  timing, bytes; diff-verified against disk, zero empty files
  (see `MANIFEST-VERIFICATION.md`).

## Reframe proof (#1 / #24, Claude v26)
Method: Sentinel-2 L2A true-colour tiles (Earth Search STAC) inverse-
mapped to local azimuthal grid, per-tile gain match, feather-blended
(blurred validity alpha, least-cloud weighted), ocean filled via land
mask (Natural Earth + Kartverket Landareal) so tile steps, cloud and
sea-ice in the sea do not show. Scene lists: `../assets/sentinel-seamless-meta.json`.
Verified full-size visually (frames shot-01-end, shot-24-end).

- **#1:** was centre 19.0°E 78.55°N, 760 km-wide — Nordaustlandet north
  coast at y −2.6% (clipped), Sjuøyane y −10.2% (out), tile seams visible.
  Now centre 19.5°E 78.60°N, **1,080 km-wide**: Sjuøyane y 8.6%,
  Kvitøya x 71.9% y 17.3%, Kong Karls Land x 68.8%, south Spitsbergen
  y 86.9%, Prins Karls Forland x 32.8% — whole main archipelago inside
  the frame, no land intersected by an edge, no seams. Bjørnøya is not
  in this frame by design (shown in shots 3/4/24); stated, not hidden.
- **#24:** was centre 24.0°E 74.0°N, 2,500 km-wide — Nordaustlandet
  y −2.0% (clipped), seams visible. Now centre 24.5°E 73.90°N,
  **2,950 km-wide**: Sjuøyane y 3.1%, Kvitøya y 7.4%, Bear Island
  y 45.5%, North Cape y 68.3%, Kola east y 87.2% — Svalbard complete,
  no seams. Non-subject land at frame edges (Franz Josef Land north,
  mainland/Kola south, Greenland west) is ordinary map framing.
- Same seamless treatment applied to #15/#16/#19/#23 bases (seams were
  visible there too; Cuba lesson: clean every frame on the base).

## Cuba lessons applied
- Single-outline arrows: casing polygon around shaft+head drawn first,
  fill after, no dark line across the neck (zoom proof in
  `contact-sheets/arrow-zoom-shot17.jpg`). Arrows D reduced-glow lane,
  navy casing, gold centreline, drawn on in frac states (shots 5/17/19).
- Pill writes on at 0:10.0, fully visible and held through CTA slot;
  end CTA pill held (shot 24). First-10s pain → CTA → end CTA.
- Visual plate for every hook sentence; sentence-by-sentence match in
  manifest; labels checked for collisions on contact sheets; credits
  author+licence on screen for CC BY/BY-SA, off land where possible.
- No empty files: manifest diff-verified, every file >0 bytes, all
  frames 1920×1080.

## Honest gaps / gates still owed
1. **Owner's yes on rendered maps** (shots 3/21/22 Kartverket renders;
   Sentinel/NASA labelled views) — build-for-review only until then.
2. **BY-SA share-alike decision** (shots 2/11/14) — flagged in licence
   list v5, not decided here.
3. **Human listen** — hook timing is silence-measured, not ear/ASR.
4. Claude PASS on frames, then ChatGPT thumbnail/retention/hooks.
5. #20 IBCAO whole figure framed (panel (a) ≈1080px alone; no upscale).
6. Sentinel wide views at tile-preview resolution (≈320 m/px), softer
   than full COG; Kartverket licence-version discrepancy flagged in v5.
7. #15/#16/#23 seamless bases are ocean-fill post-processes of the
   existing full-res COG mosaics (same centre/width); #16 thumbnail
   re-produce was blocked when the S3 tile host became unreachable on
   23 Dec. #19/#24 uncovered-land silhouettes at frame edges were faded
   to the ocean gradient; subject land is real imagery throughout.
No publish before all gates. No picture lock claimed.
