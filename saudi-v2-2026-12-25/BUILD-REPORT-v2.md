# Saudi–Houthis master v2 — build report (25 Dec 2026)
Claude FIX verdict 25 Dec 2026 06:54 PKT section (B), saved whole at
cuba-2026/reviews/CLAUDE-VERDICT-SVALBARD-V5-SAUDI-V1-2026-12-25.md,
applied whole. Nothing published/uploaded. Claude/ChatGPT not contacted.

## Master
- build/saudi-houthis-master-1080p-v2.mp4 — 1920x1080, 30fps, 341.46s,
  113,951,523 bytes, md5 9a3ee10151b7edfe3db9933c3f587510
- build/saudi-houthis-review-720p-v2.mp4 — 68,551,136 bytes,
  md5 8f1311eba9bcda03360ee417e237a857 (same audio)
- build/saudi-houthis-review-480x270-v2.mp4 — 480x270, 30fps, with audio,
  20,535,897 bytes (<25MB), md5 0bcde0299cd889c692f35466b3066b02
  (Claude's requested small review clip)
- build/thumbnail-v2-1280x720.jpg md5 1b66093a717d0a58667df4fe043269ba
  + thumbnail-v2-168px.jpg md5 b7b48cfb10aa13697cc2385de7582976
- End frames: build/frames-v2-master-end/shot01–40-end.jpg extracted from
  the master at shot-end minus 0.8s + contact-end-master.jpg (fix 11).
- Repo-ready copies: build/repo-package-v2/ (sources-v2.md, MANIFEST.md,
  MANIFEST-v2-addendum.md, TRANSCRIPT-AUDIO-GATE-v2.md, script-v2.md,
  thumbnail v2, contact sheet). Review clips/master stay in build/.

## Map count proof (fix 5)
40 shots, one beat each (v1 holds shots 25/28 split; every beat own shot).
26 distinct real MAP files, counted honestly (no crops, no reuse counted):
shots 1,4,5,6,8,9,10,11,13,14,15,17,18,20,26,28,29,30,31,32,33,34,36,37,
39,40. Files: 01 relief, 04 control 2016, 36 CIA Yemen 2002, 06 locator,
08 density, 09 control 2015, 41 Taiz front, 11 CIA physiography,
30 Al Hudaydah governorate, 14 Hudaydah 2018, 31 governorates named,
17 Arabian Peninsula, 18 CIA Saudi 2003, 33 Iran–Yemen locator,
40 Jazan provinces, 38 Arabian Peninsula orthographic, 34 Saudi
orthographic, 47 control Aug 2022, 23 governorates English, 35 Taiz roads,
32 Red Sea topographic, 24 Oman–Yemen locator, 48 control Jan 2026,
39 Yemen w2 locator, 51 governorates colour, 29 Yemen relief.
Other 14 shots: satellite 2,3,7; photos 12,16,19,21,22,23,24,25,27,35,38.
New maps licence-verified on Commons file pages (assets/MANIFEST-v2-addendum.md).

## Claude fixes 1–12
1. Tehran rally/Fars shot removed. Beat 20 now Iran–Yemen locator map;
   beats 21/22 clear Shahed-136 exhibition photos (Kermanshah/Qom, CC BY 4.0,
   no watermark), labelled illustrative.
2. Shot 15: 1902 harbour out; governorates-named map, Al Hudaydah marked.
3. Shot 35: al-Mashat verified (right-hand man, file page/manifest),
   cropped alone (assets/52-…-crop-2020.jpg, credit retained).
4. Old shot 25 split into beats 30–33 own shots; plates inside frame,
   one plate per shot, map not covered; stray "1: Al Hudaydah" legend
   cropped out of shot 31 (a tiny "1" remnant remains at bottom-left edge).
5. Maps 26 distinct (proof above), holds split, weak photos swapped.
6. Legends+dates added: shot 4 (21 Feb 2016, green/pink), shot 8
   (2013 data, dark=denser), shot 9 (26 Mar 2015, green/pink);
   also shots 30/36 control legends+dates.
7. Shot 11 Sanaa marked + labelled on CIA physiography map.
8. Shot 25 lane removed; plate "CAN COST 60–200× THE DRONE (EST.)".
9. Shot 40 ends on Yemen relief map; subscribe pill clear of any label;
   no Patriot label in final shot.
10. Thumbnail v2: arrow removed entirely.
11. End-frames sheet from master at end−0.8s, no crossfade overlay.
12. Currency beats 33–36 confirmed vs Reuters (20 Jul 2026 embargo wire),
    Al Jazeera 30 Nov 2026 quoting Reuters/al-Mashat, UN Envoy office
    roadmap page — sources-v2.md addendum. No wording softening needed.
Human-listener note: beat 36 VO checked — faster-whisper small.en hears
"accept" (prob 0.87 on isolated line; full-master transcript also
"accept"). base.en had heard "except" at 0.33. VO not regenerated;
human listen still owed.

## Kept learnings / QC
- First-10s pain (ends 9.97s) → CTA 10.1s; end CTA beat 40 + 10s tail.
- Arrows D lanes drawn on (shots 2, 9, 26) static lane + travelling token;
  all plates/labels written on; zoom 1.00→1.04 + slow pan drift + 0.8s
  crossfades; sentence-by-sentence beat match (40/40).
- Audio: asplit voice before ducking ([vo]asplit=2[vo_key][vo_mix]).
  Master measured −14.13 LUFS, TP −2.33 dBFS.
- Freeze check: freezedetect n=0.003 d=1 — zero freezes ≥1s
  (first render had two ~1.0s near-freezes on map holds; pan drift added,
  re-rendered, re-checked clean).
- Audio gate step 2 PASS: build/TRANSCRIPT-AUDIO-GATE-v2.md — full
  faster-whisper small.en transcript of exact master (md5 above) vs
  script: all 40 beats present, no 15s speech gap.

## Owed / not claimed
- Human listen exact master start-to-finish: OWNER (audio gate step 3),
  not done, not claimed. Claude cannot listen.
- Claude re-gate, then ChatGPT thumbnail/retention/hooks: parent.
- Publish only once both gates PASS on publishing version + human listen;
  any file change voids transcript + human listen.
- Known weak points: shot 5 CIA country-profile poster is busy at right;
  shot 31 tiny "1" legend remnant bottom-left; shot 35 crop is 480px-wide
  source upscaled (soft); orthographic locators (28/29/37) are globe-style;
  control-map colours labelled from file-page descriptions, dates on plates.
