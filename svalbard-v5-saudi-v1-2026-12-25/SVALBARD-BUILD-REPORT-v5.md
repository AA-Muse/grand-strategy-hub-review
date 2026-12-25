# Svalbard full video v5 — build report (25 Dec 2026)
Claude combined verdict 25 Dec 2026 01:36–01:41 PKT applied WHOLE
(exact verdict: ../../cuba-2026/reviews/CLAUDE-VERDICT-COMBINED-SVALBARD-CUBA-SAUDI-2026-12-25-0136.md,
section (A) + audio gate (B)4). Claude: STOP, do not publish v4 — VO
disappeared after the hook (Whisper: no speech 13–315s), same Cuba mix
bug. NOT picture lock, no PASS claimed. Nothing published/uploaded;
Claude/ChatGPT NOT contacted by this build (parent owns gates; Claude
limit >90% used, resets 06:30 PKT 25 Dec). Script/VO/timings unchanged.
Previous learnings kept: first-10s pain then CTA + end CTA, all text
written/animated, Arrows D lanes drawn on, readable text, native 30fps,
eased transitions, shot 19 no zoom, zooms move map-layer elements only.
PASS items kept unchanged: 1 plates at 1:16.6, 3 headline at 4:55.9,
4 shot 10 arrowheads, 5 rings shots 9/12, 8 thumbnail (thumbnail-v2
unchanged, md5 f5aa9d7e21d3b33e348a5d3e91539e95).

## Fixes applied (Claude numbering)
1. MIX REPAIR (blocker): voice split with `asplit=2[vo_sc][vo_mix]`
   before sidechain ducking and amix. Root cause: v4 consumed `[vo]`
   twice (sidechain key + amix input) without asplit, so the body VO
   never reached the mix. Mix loudness confirms: v4 mix −29.07 LUFS
   (music only) → v5 mix −20.95 LUFS (VO present full length).
   PROOF (audio gate B4): full machine transcript of the EXACT master
   (faster-whisper small.en, int8, beam 5, no VAD) compared line by
   line with script-v4 — **PASS**: 49/49 sentences present (word recall
   min 0.80, shot 24.3; next 0.81/0.83), 0 missing, 0 fifteen-second
   speech windows with no transcript, 604 transcript words, last word
   ends 304.8s (end CTA heard). Files: transcript-v5.txt/.json,
   transcript-compare-v5.md (per-line table), transcribe_compare_v5.py.
   Claude cannot listen and never claims to; human listen on the exact
   1080p master is STILL OWED before publish (gate B4 step 3).
2. 3:54.8 (shot 20 stage 3): old plate "NORWAY: equal treaty rights
   stop at the territorial sea" fades out fully over 0.55s, THEN
   "RUSSIA + OTHERS: they reach farther out" writes on (start delayed
   0.60s after the switch). No ghost text (verified 234.5/235.1/235.5/
   236.5s in fix-proof-v5.jpg: old fading alone, then new writing alone).
3. Shot 22 pulsing ring deleted entirely (marked empty sea). Freeze
   check still zero events ≥1s (map zoom carries motion).
4. Shot 12 crossed-out naval symbol moved inside the red ring, off land
   at (1150,620) SE sea inside the ellipse — NOT in the Barents Sea
   (Claude: his earlier placement instruction was wrong). Ring itself
   unchanged (PASS item 5).
5. Shot-ends contact sheet redone from the encoded master at shot
   end −0.8s (before the 0.6s crossfade), each cell labelled shot+time:
   contact-sheets/master-shot-ends-v5.jpg — no two shots overlaid.
   Fix-proof sheet also redone: contact-sheets/fix-proof-v5.jpg.

## Files (all in full-v1/, workspace)
- svalbard-master-1080p-v5.mp4 — 174,830,478 bytes,
  md5 aa80670c81badd910468b169f84a9d9e
- svalbard-review-720p-v5.mp4 — 67,540,029 bytes,
  md5 6ca654cb7733b378fd119d5502ae6f39
- hook-clip-v6.mp4 — 5,866,906 bytes, 13.000s, 390 frames,
  md5 945457ae2d7d3676e7f1f9ac8bbf6847 (hook audio changed with the mix
  repair + segment gain +0.05dB, so a new hook clip is included)
- transcript-compare-v5.md — md5 76dfc7ade165a61dd5eaf84dc6c2a5e3
  (gate verdict PASS, per-line table; master name+md5 recorded inside)
- transcript-v5.txt — md5 3dd261b856355703a22569665fa87e63
- transcript-v5.json — md5 8bc3c9009e696096c506414d868f47bf
  (segments + word timestamps)
- build_full_v5.py — md5 749f16d1d8d3d75aa7564cf1f3d69b76
  (render / samples / render reuse-audio modes)
- transcribe_compare_v5.py — md5 e7a7c64dcb9423782f3dff2dcf0cfcae
- make_sheets_v5.py — md5 8bcdecf99b40c3d161225f3eec07fefb
- contact-sheets/master-shot-ends-v5.jpg —
  md5 73852e7c5c9141a8e60a0a906dd56b38
- contact-sheets/fix-proof-v5.jpg — md5 76cc19bbd168b21c4153bbbade2e7956
- timings-v5.json — md5 40d51027bfaf503e7eeccea105cc0f24
  (identical boundaries to v3/v4)
- audio-measure-v5.json — md5 baf42fb32112f6cf742480b41e11e0fe
- render-v5.log (first attempt: audio built+measured, picture render
  died silently ~frame 900 — partial master deleted; measured audio
  reused), render-v5b.log (final, EXIT 0, reuse-audio), transcript-v5.log,
  frames-v5/ pre-render samples.

## Measurements (ffprobe/loudnorm/freezedetect on final master)
- Duration 314.995s (5:15), 1920x1080, native 30fps, 9,449 frames,
  h264 crf19 + AAC 192k 48kHz stereo. Review 1280x720, same duration/
  frames. Hook clip 1920x1080, 13.000s, 390 frames.
- Loudness overall −14.09 LUFS integrated, true peak −2.30 dBFS,
  LRA 2.6. First 13s −14.19 LUFS (TP −3.29), rest −14.07 (TP −2.29).
  Hook clip −14.20 LUFS, TP −3.27. All TP ≤ −2 dBFS.
- Freeze check: ZERO freezedetect events ≥1.0s at −60dB on master
  (incl. shot 22 with ring deleted).
- Pain ends 9.819s / pill writes 10.0–10.35 held to 13.0 / CTA speech
  10.217s / end CTA pill shot 24: unchanged (11s + 310s cells in
  fix-proof-v5.jpg; transcript confirms hook + CTA speech).

## Frame verification (read visually)
Pre-render samples (frames-v5/) + encoded-master contact sheets read:
fix-proof (fix 2 before/fading-alone/writing-alone/done, fix 4 symbol
inside ring off land, fix 3 shot 22 ring gone, PASS 1 plates, PASS 3
headline, hook pill, end CTA) and all 24 shot ends (single shots, no
overlay). Sentence-by-sentence matching is now verifiable: transcript
windows align with shot sentence starts (transcript-compare-v5.md).
Basis: sampled frames/sheets + measurements + machine transcript, not
continuous playback; audio machine-transcribed, NOT human-listened.

## Open gates (no publish)
Claude picture-lock on v5 (with transcript proof + redone shot-ends
sheet), then ChatGPT thumbnail/retention/hooks with real frames;
human listen on exact 1080p master md5 aa80670c81badd910468b169f84a9d9e
(gate B4: name/date/time + opening/each minute/end); owner
rendered-base-map yes (incl. 9/10/12); BY-SA decision shots 2/11/14
(also thumbnail photo); attributions; publish-day fact check.
Publish only once both gates PASS on the publishing version.
