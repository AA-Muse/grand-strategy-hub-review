# Saudi–Houthis master v6 — build report (26 Dec 2026)
Claude v5 re-gate verdict 26 Dec 2026 FIX applied WHOLE
(saved at cuba-2026/reviews/CLAUDE-VERDICT-REGATE-SAUDI-V5-2026-12-26.md,
exact text read before building, not shorthand). Both v4 fixes PASS
in v5, regressions none seen — everything PASSed kept identical; only
the one shot39 Sanaa dot moved. Nothing published/uploaded/pushed.
Claude/ChatGPT not contacted by this build. Script/VO/timings unchanged
(Magnus speed90 reused, 125.9 wpm; timings-v6.json byte-identical to
timings-v5.json, audio-measure-v6.json byte-identical to v5).
Claude has cleared no Saudi master; no clearance is claimed here.
Thumbnail-v3 BILLIONS VS MOUNTAINS unchanged (byte-identical, below).

## Claude v5 verdict (verbatim, as saved)
"Saudi v5: both v4 fixes PASS. One dot still needs moving, so the video
is FIX, but you can start the ChatGPT retention check now.

The clip md5 9186f2d3… matches at a37c114, and thumbnail v3 is
unchanged. The master isn't in the repo, so I haven't confirmed its
md5. I listened to nothing.

Fix | Ruling
Shots 28 and 39 production note | PASS: gone, country labels kept
Shot 28 Riyadh dot and label | PASS: dot on the star, "United Arab
Emirates" uncovered

Regressions: none seen.

• Against v4: sampled pairs from other shots look identical, with only
encoding noise.
• Motion: no off-keyframe jumps, 3 duplicate frames, and 1/90 and 0/90
near-still frames at 23s and 45s.
• Transcript (my own run): matches my v4 transcript. Loudness is
−14.1 LUFS with a −2.2 dBFS peak.

Remaining fix
• Shot 39: the red Sanaa dot sits above and left of the printed Sanaa
star, the same fault Riyadh had. Move it about 9 px right and 25 px
down at 1080p. It was already there in v4, and I missed it.

Retention: send it to ChatGPT now, since moving one dot won't change
that judgement. For v6, I only need the new clip, a shot 39 end frame,
the md5s and the transcript. If nothing else differs, it passes.

Seen: both changed shots, the dot zoom, sampled v4/v5 pairs, clip
measurements and my transcript.
Not seen: continuous playback or the 1080p master.

Still open
• Transcript against script on the exact final file.
• Human listen from start to finish on that file, checking "Riyadh"
(about 2:25), "need not all hit" (3:30) and "accept" (4:50).
• A private-copy play before going public.
• Owner's base-map yes, attributions and publish-day fact check.
Nothing gets published."

## Master
- build/saudi-houthis-master-1080p-v6.mp4 — 1920x1080, 30fps, 341.463s,
  10243 frames, 166,379,040 bytes, md5 e7171b0d1abd6207830af7bad23d59ef
- build/saudi-houthis-review-480x270-v6.mp4 — 480x270, 30fps, audio,
  341.463s, 10243 frames, 20,584,728 bytes, md5
  34da5de5439e690cf1274b58c49ba112 (Claude's requested v6 review clip)
- No 720p review encode in v6 (Claude asked only new clip + shot39 end
  frame + md5s + transcript for v6).
- Thumbnail v3 unchanged: build/thumbnail-v3-1280x720.jpg
  md5 aaaef94ec20ff746e04a5b2eb66d8ba2,
  thumbnail-v3-168px.jpg md5 d95f1d19f21a865b0589ac48e0067337
- End frames: build/frames-v6-master-end/shot01–40-end.jpg from exact
  master at shot-end minus 0.8s + contact-end-master.jpg
  md5 eb421906b8ba6b2b6faa3964b5f6d9d0 (viewed).
- Shot39 end frame: build/shot39-end-v6.jpg (copy of exact-master
  frames-v6-master-end/shot39-end.jpg) md5
  6b014754db43990e78e35415f18006ac (zoom-crop viewed, below).
- Pill frames from exact master: frame-10.5s-pill-v6.jpg
  md5 8a521318c49312ef2c2912a9b16843ed (byte-identical to v5 frame),
  frame-328.5s-pill-v6.jpg md5 887c6a87e81d6b4a4ba780404787ccd9
  (both viewed: red pill clean, no black box).

## Claude v5 FIX — per-fix proof (real frames viewed)
1. Shot 39: red Sanaa marker moved (779,501) -> (788,526), exactly
   Claude's "about 9 px right and 25 px down at 1080p". Samples first:
   zoom crops of shot39 sample mid/end (build/frames-v6/) viewed — red
   dot centred on/covering the printed Sanaa star, star no longer
   visible beside the dot, printed SANAA label readable (marker pulse
   at end partly covers the "S" — same pulse as every marker). No
   further adjustment needed; frame is the proof. Confirmed again on
   exact-master shot39 end frame zoom crop (viewed).
2. Nothing else changed: diff build/build_v6.py vs build/build_v5.py
   shows only the docstring, version output paths (frames-v6,
   timings-v6.json, audio-measure-v6.json, master/clip filenames) and
   the shot39 marker line. Sample proof: of the 80 frames-v6 mid/end
   sample frames, only shot39-mid.jpg and shot39-end.jpg differ from
   their frames-v5 counterparts; the other 78 are byte-identical.

## Kept PASSed / previous learnings never reset
- Both v4 fixes PASS in v5, unchanged: shots 28+39 production note
  gone with SAUDI ARABIA/YEMEN country labels kept; shot 28 Riyadh dot
  on the printed star, RIYADH label tight, printed "United Arab
  Emirates" uncovered (shot28 sample frames byte-identical to v5).
- All six v3 fixes PASS in v4, unchanged code paths: subscribe pill
  true-RGBA (clean at 10.5s/328.5s exact-master frames, above), shot 5
  Hodeidah dot/label, shot 32 port label, shots 28/39 CIA physiography
  relief maps whole country, shot 10 whole legend + bottom label,
  report clearance line absent.
- Stutter fix kept: sub-pixel motion every frame, mostly-linear zoom,
  no bucket/rounding. Measured on 480 clip (build/stutter-measure-v6.txt):
  duplicates MAD=0: 3 (v5: 4); near-still MAD<0.05: 450 (v5: 467);
  23s window near-still 1/90, 45s 0/90 (same as v5). Re-encode variance
  on near-static fit shots; motion/zoom code unchanged. Jump count in
  that file counts crossfade frames, not comparable to v3 jump method.
- Shot 22 portrait crop, shot 31 "1" removed: unchanged.
- First-10s pain ends 9.97s -> CTA 10.1s; end CTA beat 40 + 10s tail.
- Arrows D reduced-glow lanes drawn on (shots 2, 9, 26), static lane +
  travelling token; all plates/labels written on; 0.8s crossfades;
  leader al-Mashat as named shot 35; legends+dates on control/density
  maps; sentence-by-sentence match 40/40.
- Audio: asplit voice before ducking ([vo]asplit=2[vo_key][vo_mix]).
  Exact master measured -14.13 LUFS, true peak -2.33 dBFS (loudnorm
  measure on exact file; same as v5).
- Freeze: freezedetect n=0.003 d=1 on exact master — zero freezes.
- Audio gate step 2: build/TRANSCRIPT-AUDIO-GATE-v6.md
  md5 09548cb3d7fb125d94dda264fa8d13f8 — full faster-whisper small.en
  transcript of exact v6 master (md5 above) vs script: all 40 beats
  present, missing none, no 15s speech gap; identical to v5 transcript
  except the master filename/md5 line. Machine-heard checks:
  "Riyadh" 142.2s (~2:25), "need not all hit" 208.9s (~3:30),
  "accept" 294.5s (~4:55) — machine transcript, NOT listening.
  Claude cannot listen and never claimed to; human listen owed.

## Map count proof (honest, filler excluded)
Unchanged from v5: 40 shots, one beat each. 25 distinct real MAP
source files (no crops/derivatives counted twice, no reuse counted):
shots 1,4,5,6,8,9,10,11,13,14,15,17,18,20,26,28,29,30,31,32,33,34,
36,37,40. Shot 39 relief map is the same CIA physiography family as
shot 11, NOT counted as distinct. Still >=20. Other shots: satellite
2,3,7; photos 12,16,19,21,22,23,24,25,27,35,38; shot 39 relief
(not counted, above).

## Disk
Quota exceeded during v6 concat (filesystem still showed 46G free;
user quota is the binding limit) and again during end-frame extraction.
Freed recreatable items only, no master/publish input deleted:
old sample/end frames frames-v4, frames-v4-master-end, frames-v5,
frames-v5-master-end (~76MB, regenerable from their build scripts/
masters), and superseded review encodes saudi-houthis-review-720p-v2.mp4
(66MB) + saudi-houthis-review-720p-v3.mp4 (85MB), regenerable from
their kept masters (same precedent as v5 deleting 720p v1). Render
segment files + final-audio FLAC in /tmp removed after master mux, as
render_lib does. All masters v1–v6 kept. Concat/mux and 480 encode
were then completed with the exact commands build_v6.py/render_lib use
(segment frames total 10243, verified).

## Owed / not claimed
- Human listen exact v6 master start-to-finish: OWNER (audio gate
  step 3), not done, not claimed, incl. "Riyadh" ~2:25, "need not all
  hit" ~3:30, "accept" ~4:50. Claude cannot listen. Private-copy play
  owed before public.
- Claude v6 re-gate (new clip + shot39 end frame + md5s + transcript,
  per his verdict); ChatGPT retention check may go now (Claude's
  ruling on v5) — neither contacted by this build.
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
