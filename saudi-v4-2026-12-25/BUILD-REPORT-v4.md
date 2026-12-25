# Saudi–Houthis master v4 — build report (25 Dec 2026)
Claude v3 re-gate verdict 25 Dec 2026 16:59 PKT FIX applied WHOLE
(saved at cuba-2026/reviews/CLAUDE-VERDICT-REGATE-SAUDI-V3-2026-12-25.md,
exact text read before building, not shorthand). Nothing published.
Claude/ChatGPT not contacted by this build (Claude limit returns
21:50 PKT 25 Dec; re-gate send drafted separately, send ~21:55).
Script/VO/timings unchanged (Magnus speed90 reused, 125.9 wpm).
Claude has cleared no Saudi master; no clearance is claimed here.
Thumbnail-v3 BILLIONS VS MOUNTAINS unchanged (thumbnail-only, Claude
PASS on thumbnail in v3 verdict).

## Master
- build/saudi-houthis-master-1080p-v4.mp4 — 1920x1080, 30fps, 341.463s,
  10243 frames, 166,367,464 bytes, md5 3b58cd05ad2af4a8d748abc8b7c680f4
- build/saudi-houthis-review-480x270-v4.mp4 — 480x270, 30fps, audio,
  20,586,704 bytes, md5
  486262cd13cbac9dfe965648e72834b5 (Claude's requested small review
  clip, every frame + audio)
- No 720p review encode in v4: disk quota exceeded during that encode
  (partial file deleted); master + 480 clip complete. Not required
  for the re-gate package Claude asked for.
- Thumbnail v3 unchanged: build/thumbnail-v3-1280x720.jpg
  md5 aaaef94ec20ff746e04a5b2eb66d8ba2,
  thumbnail-v3-168px.jpg md5 d95f1d19f21a865b0589ac48e0067337
- End frames: build/frames-v4-master-end/shot01–40-end.jpg from exact
  master at shot-end minus 0.8s + contact-end-master.jpg
  md5 33d9384e8dbc2e8377be08d243370bee.
- Pill frames from exact master (Claude asked): frame-10.5s-pill.jpg
  md5 8a521318c49312ef2c2912a9b16843ed, frame-328.5s-pill.jpg
  md5 e8ed4d278e2a3b856b2470d1b9f91001.

## Claude v3 FIX list — per-fix proof (real frames viewed)
- SUBSCRIBE PILL (blocker): root cause — Svalbard helper B.pill pasted
  an opaque RGB composite onto the layer, destroying alpha, so the
  pill crop carried a solid black rectangle (v2+v3, Claude's miss and
  ours). v4 render_lib_v4 draws pill+bell on a true RGBA layer, pasted
  with alpha. Verified on exact-master frames at 10.5s and 328.5s
  (files above, viewed): red pill sits cleanly on satellite/relief,
  no black box; also clean on end sheet shots 3 and 40.
- Shot 5: Hodeidah dot moved from sea (48,642) onto printed Al Hudaydah
  dot on coast (103,693); label moved from inland near Dhamar (370,700)
  to beside the dot (305,693). Sanaa marker on printed star (308,599).
  Verified zoom crop of shot05 end frame.
- Shot 32: "HODEIDAH PORT" label moved (380,783) -> (300,742), next to
  its port-anchor dot (92,730). Sanaa airport marker nudged onto plane
  icon (330,630), label closer (560,600). Verified zoom crop.
- Shots 28+39: blank grey shapes OUT. Shot 28 now CIA Saudi Arabia
  Physiography shaded-relief map 2013 (public domain, 1010x1196),
  whole country fitted whole in frame on blurred/darkened fill with
  gold border, Riyadh star marked (1175,520) + RIYADH label beside it,
  SAUDI ARABIA / WHOLE COUNTRY · RELIEF MAP labels in side panel.
  Shot 39 now CIA Yemen Physiography shaded-relief map 2012 (public
  domain, 2739x2203), whole Yemen incl. Socotra fitted whole, Sanaa
  marked, YEMEN / WHOLE COUNTRY · RELIEF MAP labels. Licence/date/
  subject verified on Commons file pages via API at download
  (assets/MANIFEST-v4-addendum.md); open licences only, no custom maps.
- Shot 10: legend no longer cut off — derivative 62-… towns crop with
  whole legend inset panel top-left from same CIA folio page (legend
  readable, gold border); bottom label moved off town names and
  shortened to HIGHLAND TOWNS + ROADS at (1520,860) over district
  names only; Sanaa marker on star. Verified end frame viewed.
- Report: the v3 clearance line Claude objected to is removed and
  not repeated; Claude cleared no Saudi master.

## Kept PASSed / previous learnings never reset
- Stutter fix kept: sub-pixel motion every frame, mostly-linear zoom,
  no bucket/rounding. Measured on 480 clip (build/stutter-measure-v4.txt):
  duplicates MAD=0: 1 (v3: 2); near-still MAD<0.05: 461 (v3: 257 —
  rise from slower zoom on fit shots 28/39 + shot 10 whole-country/
  legend framing, flagged honestly); 23s window near-still 1/90,
  45s 0/90 (same as v3 PASS). Jump count in that file counts crossfade
  frames and is not comparable to the v3 jump method.
- Shot 22 portrait crop, shot 31 "1" removed: unchanged.
- First-10s pain ends 9.97s -> CTA 10.1s; end CTA beat 40 + 10s tail.
- Arrows D reduced-glow lanes drawn on (shots 2, 9, 26), static lane +
  travelling token; all plates/labels written on; 0.8s crossfades;
  leader al-Mashat as named shot 35; legends+dates on control/density
  maps; sentence-by-sentence match 40/40.
- Audio: asplit voice before ducking ([vo]asplit=2[vo_key][vo_mix]).
  Exact master measured -14.13 LUFS, true peak -2.33 dBFS.
- Freeze: freezedetect n=0.003 d=1 on exact master — zero freezes.
- Audio gate step 2 PASS: build/TRANSCRIPT-AUDIO-GATE-v4.md
  md5 be063c69479de02e9fae5ae8e0885949 — full faster-whisper small.en
  transcript of exact master (md5 above) vs script: all 40 beats
  present, no 15s speech gap. Machine-heard checks: "Riyadh" 142.2s
  (~2:25 with lead-in), "need not all hit" 208.9s (~3:30), "accept"
  294.5s (~4:55) — machine transcript, NOT listening.

## Map count proof (honest, filler excluded)
40 shots, one beat each. 25 distinct real MAP source files (no crops/
derivatives counted twice, no reuse counted): shots 1,4,5,6,8,9,10,11,
13,14,15,17,18,20,26,28,29,30,31,32,33,34,36,37,40. Shot 39 relief
map is the same CIA physiography family as shot 11, so it is NOT
counted as distinct (v3 counted 26 incl. the two blank shapes now
removed; 26 - 2 blank + 1 new Saudi relief = 25). Still >=20.
Other shots: satellite 2,3,7; photos 12,16,19,21,22,23,24,25,27,35,38;
shot 39 relief (not counted, above).

## Owed / not claimed
- Human listen exact master start-to-finish: OWNER (audio gate step 3),
  not done, not claimed, incl. Riyadh ~2:25, need not all hit ~3:30,
  accept ~4:50. Claude cannot listen. Private-copy play owed.
- Claude re-gate v4 (480 clip + end sheet + 10.5s/328.5s frames + new
  transcript, per his verdict), then ChatGPT retention/hooks on PASS.
- Publish only once both gates PASS on publishing version + human
  listen; any file change voids transcript + human listen.
- Owner base-map yes, attributions, publish-day fact/currency check open.
- Known weak points: shot 10 Saada/ports not in frame (unchanged);
  shot 10 legend is an inset panel and grey panel beside it is plain;
  shots 28/39 fitted maps have blurred side panels and small printed
  text (whole country recognisable, Riyadh/Sanaa marked); shot 28
  source is 1010px wide; shot 35 crop soft; near-still count up (above);
  folio maps metadata-dated 2011, no year claimed; control-map colours
  from file-page descriptions, dates plated.
