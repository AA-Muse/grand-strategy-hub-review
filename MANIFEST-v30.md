# Cuba v30 manifest (changed-files package vs v29)

Master (local workspace, NOT in review package):
  build/full-v30/cuba-full-v30.mp4
  146946281 bytes, md5 a79a76ed7c51d2377418c89b5d3c3676, 1920x1080 30fps native render,
  r_frame_rate 30/1, avg_frame_rate 30/1, nb_frames 9240,
  308.000s encoded (timings total 308.010s), decode clean (full ffmpeg null decode, no errors), libx264 crf22 preset medium;
  audio AAC 192k, recipe identical to v29 (opening pain Magnus speed130
  130.3wpm, pill held to 10.0s; loudnorm-linear + gain 1.79dB + limiter 0.68;
  final audio -14.06 LUFS / -2.58 dBTP,
  encoded master -14.06 LUFS / -2.60 dBTP,
  review clip -14.06 LUFS / -2.60 dBTP).
Review clip: cuba-review-v30.mp4 (in package, size below), 960x540 30fps.
Opening clip: cuba-opening-v30.mp4 first 14s, 960x540 30fps.
Build: build/build_v30.py + build/assemble_v30.py + build/package_v30.py.
Changed vs v29 (Claude v29 TWO items): 21->22 eased 0.6s crossfade
  restored (legacy shot-21 exclusion removed); shot-17 push-in capped
  1.00->1.03 right-anchored, Playa Giron dot fully inside; evidence
  frames, clips, README, MANIFEST-v30, proof sections 15-16,
  timings-v30, FPS-TRANSITION-CHECK-v30, Claude v29 verdict whole.
Unchanged vs v29, not in package: frames-full 30/30 +
  animation-states 90/90 byte-identical (md5-verified
  vs v28 copies v29 verified identical); all other files stay in repo.
  No zero-byte file in package (verified below).

Package files (size bytes):

      3480  CLAUDE-VERDICT-V29-SVALBARD-V3-2026-12-24.md
      3561  FPS-TRANSITION-CHECK-v30.md
     11740  PREVIOUS-LEARNINGS-PROOF.md
      2565  README.md
   2407704  cuba-opening-v30.mp4
  23031637  cuba-review-v30.mp4
    302551  shot17-end-at-152.55-dot-inside.jpg
      3548  timings-v30.json
    223301  transition-21-22-at-180.45-before.jpg
    215601  transition-21-22-at-180.70-early-blend.jpg
    210025  transition-21-22-at-180.85-mid-blend.jpg
    203366  transition-21-22-at-181.00-late-blend.jpg
    206635  transition-21-22-at-181.30-after.jpg

Total package files excluding this manifest: 13
Zero-byte files: none (verified).
