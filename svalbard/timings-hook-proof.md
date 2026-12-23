# Hook clip v3 — timings and measurements (23 Dec 2026)

File: `hook-clip-v3.mp4`, built by `build_hook_clip_v3.py`.

- Duration 13.000 s, 1920×1080, 30 fps native, 390 individually rendered
  frames, 0 consecutive duplicate frames (389/390 unique frame hashes
  after encode; frames 383/385 quantise identical, non-consecutive).
- Audio: Magnus hook+CTA (`vo-hook/hook-plus-cta-proof-speed81.mp3`),
  loudnorm + gain + limiter. Measured (ffmpeg ebur128): **−14.2 LUFS**
  integrated, **true peak −2.1 dBFS**. No music yet.
- Timeline: shot 1 archipelago 0–2.41 s, shot 2 Barentsburg 2.41–5.11 s,
  shot 3 FPZ zone 5.11–13.0 s; 0.35 s crossfades at joins.
- Pain speech ends **9.819 s** (silence-measured on the VO, as v2);
  CTA speech starts ~10.2 s. Subscribe pill writes **10.0–10.35 s** and
  is held through **13.0 s**.
- Claude v28 fix: zoom (1.00→1.04 per shot) applies to the **picture
  only**; plates, labels, scale bars and credits are fixed overlays.
  Verified on extracted frame 147 (shot 2 zoom end): BY-SA credit fully
  in frame; frame 389: pill + plate + credit fixed.
- Human listen still owed: timings are measured, not ear/ASR verified.
