# Saudi–Houthis master v5 — build report (26 Dec 2026)
Claude v4 re-gate verdict 26 Dec 2026 FIX applied WHOLE
(saved at cuba-2026/reviews/CLAUDE-VERDICT-REGATE-SAUDI-V4-2026-12-26.md,
exact text read before building, not shorthand). All six v3 fixes PASS
in v4, regressions none seen — everything PASSed kept identical; only
the two v5 text items changed. Nothing published/uploaded/pushed.
Claude/ChatGPT not contacted by this build. Script/VO/timings unchanged
(Magnus speed90 reused, 125.9 wpm; timings-v5.json byte-identical to
timings-v4.json, audio-measure-v5.json byte-identical to v4).
Claude has cleared no Saudi master; no clearance is claimed here.
Thumbnail-v3 BILLIONS VS MOUNTAINS unchanged (byte-identical, below).

## Master
- build/saudi-houthis-master-1080p-v5.mp4 — 1920x1080, 30fps, 341.463s,
  10243 frames, 166,368,613 bytes, md5 9dc6ee6644bc9f0c1b0f0390fbc3c52e
- build/saudi-houthis-review-480x270-v5.mp4 — 480x270, 30fps, audio,
  341.463s, 10243 frames, 20,580,749 bytes, md5
  9186f2d3f883f374e4ee2f76ebf601a4 (Claude's requested v5 review clip)
- No 720p review encode in v5 (disk; Claude asked only 480 clip + end
  sheet + new transcript for v5).
- Thumbnail v3 unchanged: build/thumbnail-v3-1280x720.jpg
  md5 aaaef94ec20ff746e04a5b2eb66d8ba2,
  thumbnail-v3-168px.jpg md5 d95f1d19f21a865b0589ac48e0067337
- End frames: build/frames-v5-master-end/shot01–40-end.jpg from exact
  master at shot-end minus 0.8s + contact-end-master.jpg
  md5 45acf9ff17c75093855279e2ce2ed2ca (viewed).
- Pill frames from exact master: frame-10.5s-pill-v5.jpg
  md5 8a521318c49312ef2c2912a9b16843ed (byte-identical to v4 frame),
  frame-328.5s-pill-v5.jpg md5 46eed60248ab80ece7165dbb621bd8c5
  (viewed: red pill clean on relief, no black box).

## Claude v4 FIX list — per-fix proof (real frames viewed)
1. Shots 28+39: "WHOLE COUNTRY · RELIEF MAP" label DELETED both shots.
   Shot 28 keeps SAUDI ARABIA side label (355,880) size48; shot 39 keeps
   YEMEN (280,880) size56. Verified on sample mid/end frames and exact-
   master end frames shot28-end.jpg / shot39-end.jpg (viewed): no
   WHOLE COUNTRY text anywhere; nothing else on either shot changed.
2. Shot 28: red marker moved (1175,520) -> (1163,510), onto the printed
   Riyadh star; RIYADH label tightened (1320,545) size42 -> (1240,545)
   size36. First try at parent-measured (1148,513) left the printed star
   visible ~13px right of the dot on zoomed sample frames, so marker
   shifted +15/-3 and re-sampled: zoom crops of shot28 mid/end now show
   the red dot centred on/covering the printed star (star no longer
   visible beside the dot), label tight below-right of the marker, and
   printed "UNITED ARAB EMIRATES" fully uncovered (also confirmed on
   exact-master shot28 end frame, viewed). Marker pulse at mid-shot
   partly covers the printed "R" of RIYADH — same pulse as every marker.

## Kept PASSed / previous learnings never reset
- All six v3 fixes PASS in v4, unchanged code paths: subscribe pill
  true-RGBA (clean at 10.5s/328.5s exact-master frames, above), shot 5
  Hodeidah dot/label, shot 32 port label, shots 28/39 CIA physiography
  relief maps whole country (only labels/marker above changed), shot 10
  whole legend + bottom label, report clearance line absent.
- Stutter fix kept: sub-pixel motion every frame, mostly-linear zoom,
  no bucket/rounding. Measured on 480 clip (build/stutter-measure-v5.txt):
  duplicates MAD=0: 4 (v4: 1); near-still MAD<0.05: 467 (v4: 461);
  23s window near-still 1/90, 45s 0/90 (same as v4 PASS). Small
  duplicate/near-still rise is re-encode variance on near-static fit
  shots; motion/zoom code unchanged, flagged honestly. Jump count in
  that file counts crossfade frames, not comparable to v3 jump method.
- Shot 22 portrait crop, shot 31 "1" removed: unchanged.
- First-10s pain ends 9.97s -> CTA 10.1s; end CTA beat 40 + 10s tail.
- Arrows D reduced-glow lanes drawn on (shots 2, 9, 26), static lane +
  travelling token; all plates/labels written on; 0.8s crossfades;
  leader al-Mashat as named shot 35; legends+dates on control/density
  maps; sentence-by-sentence match 40/40.
- Audio: asplit voice before ducking ([vo]asplit=2[vo_key][vo_mix]).
  Exact master measured -14.13 LUFS, true peak -2.33 dBFS (loudnorm
  measure on exact file; same as v4).
- Freeze: freezedetect n=0.003 d=1 on exact master — zero freezes.
- Audio gate step 2: build/TRANSCRIPT-AUDIO-GATE-v5.md
  md5 5cc8c3fbac60c6e35715eb0d35c3c527 — full faster-whisper small.en
  transcript of exact v5 master (md5 above) vs script: all 40 beats
  present, missing none, no 15s speech gap. Machine-heard checks:
  "Riyadh" 142.2s (~2:25), "need not all hit" 208.9s (~3:30),
  "accept" 294.5s (~4:55) — machine transcript, NOT listening.
  Claude cannot listen and never claimed to; human listen owed.

## Map count proof (honest, filler excluded)
Unchanged from v4: 40 shots, one beat each. 25 distinct real MAP
source files (no crops/derivatives counted twice, no reuse counted):
shots 1,4,5,6,8,9,10,11,13,14,15,17,18,20,26,28,29,30,31,32,33,34,
36,37,40. Shot 39 relief map is the same CIA physiography family as
shot 11, NOT counted as distinct. Still >=20. Other shots: satellite
2,3,7; photos 12,16,19,21,22,23,24,25,27,35,38; shot 39 relief
(not counted, above).

## Disk
Quota exceeded during v5 samples. Freed recreatable items only, no
publish input/master deleted: ~/.cache/pip + ~/.cache/bun (~118MB),
old sample/end frames frames-v1, frames-v2, frames-v3,
frames-v2-master-end, frames-v3-master-end (~103MB, regenerable from
their build scripts/masters), and saudi-houthis-review-720p-v1.mp4
(60MB review encode, regenerable from v1 master, which is kept).
All masters v1–v5 kept.

## Owed / not claimed
- Human listen exact v5 master start-to-finish: OWNER (audio gate
  step 3), not done, not claimed, incl. "Riyadh" ~2:25, "need not all
  hit" ~3:30, "accept" ~4:50. Claude cannot listen. Private-copy play
  owed before public.
- Claude v5 re-gate (480 clip + end sheet + new transcript, per his
  verdict); ChatGPT hook may go now, retention held until v5 passes
  (Claude's ruling) — neither contacted by this build.
- Publish only once both gates PASS on publishing version + human
  listen recorded + private-copy play; any file change voids
  transcript + human listen. Nothing published.
- Owner base-map yes, attributions, publish-day fact/currency check open.
- Known weak points carried unchanged: shot 10 Saada/ports not in frame;
  shot 10 legend is an inset panel and grey panel beside it is plain;
  shots 28/39 fitted maps have blurred side panels and small printed
  text (whole country recognisable, Riyadh/Sanaa marked); shot 28
  source is 1010px wide; shot 35 crop soft; near-still count (above);
  folio maps metadata-dated 2011, no year claimed; control-map colours
  from file-page descriptions, dates plated.
