# Saudi–Houthis master v3 — build report (25 Dec 2026)
Claude re-gate verdict 25 Dec 2026 12:02 PKT section (B) FIX applied
whole (saved at cuba-2026/reviews/CLAUDE-VERDICT-REGATE-SVALBARD-CLIP-
SAUDI-V2-2026-12-25.md). Nothing published/uploaded public. Claude/
ChatGPT not contacted (Claude limit resets 16:50 PKT; re-gate separate).
Script/VO/timings unchanged from v2 (Magnus speed90 reused, 125.9 wpm).

## Master
- build/saudi-houthis-master-1080p-v3.mp4 — 1920x1080, 30fps, 341.46s,
  10243 frames, 162,322,431 bytes, md5 b652bce3496b87a800c0142c9864e935
- build/saudi-houthis-review-480x270-v3.mp4 — 480x270, 30fps, audio,
  20,596,279 bytes (<25MB), md5 65e18b70693bb7670d805f1362e113ce
  (Claude's requested small review clip, every frame + audio)
- build/saudi-houthis-review-720p-v3.mp4 — 88,898,227 bytes,
  md5 ed6817992e5750f11b21b47dd37fc942 (same audio)
- Thumbnail v3 (ChatGPT thumbnail/title gate 25 Dec 12:06 PKT FIX
  7.0/10, verdict cuba-2026/reviews/CHATGPT-VERDICT-SVALBARD-V5-SAUDI-
  THUMB-2026-12-25.md): text BILLIONS VS DRONES -> BILLIONS VS
  MOUNTAINS, Yemen Highlands background + both weapon images kept, no
  redesign (potential 8.5). Thumbnail-only change; Claude clearance
  stands for master. build/thumbnail-v3-1280x720.jpg
  md5 aaaef94ec20ff746e04a5b2eb66d8ba2
  + thumbnail-v3-168px.jpg md5 d95f1d19f21a865b0589ac48e0067337
  (readable full size + 168px; supersedes thumbnail-v2 1b66093a…)
- End frames: build/frames-v3-master-end/shot01–40-end.jpg from exact
  master at shot-end minus 0.8s + contact-end-master.jpg.
- Repo-ready copies: build/repo-package-v3/ (480p clip, contact sheet,
  thumbnail, this report, transcript, manifests, sources, script,
  stutter/audio measures, timings).

## Claude FIX list — per-fix proof
- STUTTER (blocker): root cause v2 render_lib zoom_crop bucketed zoom
  to 40 steps/shot (round(frac*40)/40) + pan focus rounded to 0.01, so
  camera held ~6 frames then jumped. v3 render_lib_v3: sub-pixel motion
  EVERY frame — float-box PIL resize (Svalbard smooth method), zoom
  1.00->1.04 mostly-linear profile 0.82p+0.18ease(p) (velocity never
  ~0 at shot ends), continuous pan drift, no bucket/rounding in camera;
  markers pulse continuously. Measured same method on 480p clips
  (frame MAD, spike vs local median, keyframe grid excluded;
  build/stutter-measure-v3.txt): v2 jumps off-keyframe 903 -> v3 25;
  duplicates 37 -> 2; near-still frames (MAD<0.05) 5414 -> 257;
  median MAD 0.039 -> 0.226. At Claude's 23s/45s windows: v3 near-still
  1/90 and 0/90 (v2: 57/90, 51/90), median MAD 0.231/0.251 smooth.
  Remaining 25 off-keyframe spikes: CTA pill start 10.2s, dense CIA
  map shot18 144–148s + highlands photo shot25 203–206s (480p
  downscale aliasing), end crossfade 327.9s — not hold-then-jump.
  (Claude's own v2 count was 391 by his method; ours differs, applied
  identically to both clips.)
- Shot 32: Taiz street map OUT. CIA Map Folio transportation map
  (PD, cropped, airport/port/roads legend in frame); Sanaa airport +
  Hodeidah port marked+labelled; plate salaries/oil/roads/airport/port.
- Shot 10: Taiz front OUT. CIA Map Folio Sanaa Governorate map (PD,
  cropped): northern highland towns (Sanaa, Amran, Raydah, Khamir,
  Al Mahwit…) + major/minor roads legend in frame. Saada/ports named
  in VO are not in this frame (flagged weak spot).
- Shot 5: crowded CIA poster OUT. CIA Map Folio terrain map (PD,
  cropped): clean terrain, western mountains, Sanaa + Hodeidah port
  marked+labelled, Aden/Mocha printed.
- Shot 39: Arabic governorates OUT. Afakii blank governorates
  (CC BY-SA 4.0) + English YEMEN / YEMEN GOVERNORATES labels; no Arabic.
- Shots 28/29: globe pair broken. Shot 28 now FShbib Saudi 13-regions
  map (CC BY-SA 4.0, English label added; base unlabelled); shot 29
  keeps Saudi orthographic globe. No longer near-identical.
- Shot 22: uniformed portrait cropped out (54-…-crop, x>=340/1280;
  TV also out, drone whole).
- Shot 31: "1" removed (and unexplained "2" likewise) from cleaned
  derivative 53-…; manifest "6736" date corrected in
  MANIFEST-v2-addendum.md (Commons metadata error; date not stated,
  first revision 8 Dec 2009, no year on screen).

## Map count proof (honest, filler excluded)
40 shots, one beat each, sentence-by-sentence match 40/40.
26 distinct real MAP source files (no crops/derivatives counted twice,
no reuse): shots 1,4,5,6,8,9,10,11,13,14,15,17,18,20,26,28,29,30,31,
32,33,34,36,37,39,40. Files: 01 relief, 04 control 2016, 55 CIA
terrain folio, 06 locator, 08 density, 09 control 2015, 56 Sanaa
Governorate folio, 11 CIA physiography, 30 Al Hudaydah governorate,
14 Hudaydah 2018, 31 governorates named, 17 Arabian Peninsula,
18 CIA Saudi 2003, 33 Iran–Yemen locator, 40 Jazan provinces,
58 Saudi regions, 34 Saudi orthographic, 47 control Aug 2022,
23/53 governorates English (one source), 57 CIA transportation folio,
32 Red Sea topographic, 24 Oman–Yemen locator, 48 control Jan 2026,
39 Yemen w2 locator, 59 governorates blank, 29 Yemen relief.
Other 14 shots: satellite 2,3,7; photos 12,16,19,21,22,23,24,25,27,
35,38. New maps licence-verified on Commons file pages
(assets/MANIFEST-v3-addendum.md): PD / CC BY-SA only, no NC/ND.

## Kept learnings / QC (previous lessons never reset)
- First-10s pain ends 9.97s -> CTA 10.1s; end CTA beat 40 + 10s tail.
- Arrows D reduced-glow lanes drawn on (shots 2, 9, 26), static lane +
  travelling token (chevrons NOT BETTER respected); all plates/labels
  written on; 0.8s crossfades; leader al-Mashat as named shot 35;
  legends+dates on control/density maps; thumbnail arrow-free; v3 text per ChatGPT gate above.
- Audio: asplit voice before ducking ([vo]asplit=2[vo_key][vo_mix]).
  Exact master measured -14.13 LUFS, true peak -2.33 dBFS.
- Freeze: freezedetect n=0.003 d=1 on exact master — zero freezes.
- Audio gate step 2 PASS: build/TRANSCRIPT-AUDIO-GATE-v3.md — full
  faster-whisper small.en transcript of exact master (md5 above) vs
  script: all 40 beats present, no 15s speech gap. Claude's human-
  listener checks heard by model: "Riyadh" ~2:25 yes, "need not all
  hit" ~3:30 yes, "accept" beat 36 yes (machine, not listening).

## Owed / not claimed
- Human listen exact master start-to-finish: OWNER (audio gate step 3),
  not done, not claimed. Claude cannot listen. Private-copy play owed.
- Claude re-gate (480p clip + new transcript first, per his verdict),
  then ChatGPT retention/hooks (thumbnail/title FIX applied in v3 thumbnail; re-check with retention send).
- Publish only once both gates PASS on publishing version + human
  listen; any file change voids transcript + human listen.
- Owner base-map yes, attributions, publish-day fact/currency check open.
- Known weak points: shot 10 Saada/ports not in frame; shot 28/39 base
  maps unlabelled (English labels added in edit); shot 35 crop soft
  (480px source, Claude PASS soft); shot 18/25 residual 480p aliasing
  spikes (above); folio maps metadata-dated 2011, no year claimed;
  Sanaa airport marker approximate (north of city, printed symbol
  small); control-map colours from file-page descriptions, dates plated.
