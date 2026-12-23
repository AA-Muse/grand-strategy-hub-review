# Cuba v29 manifest (changed-files package vs v28)

Master (local workspace, NOT in review package):
  build/full-v29/cuba-full-v29.mp4
  146304624 bytes, md5 45aa98857f4c9dc4e55d344fe3d79199, 1920x1080 30fps native render,
  r_frame_rate 30/1, avg_frame_rate 30/1, nb_frames 9240,
  308.000s encoded (timings total 308.010s), decode clean (full ffmpeg null decode, no errors), libx264 crf22 preset medium;
  audio AAC 192k, recipe identical to v28 (opening pain Magnus speed130
  130.3wpm, pill held to 10.0s; loudnorm-linear + gain 1.79dB + limiter 0.68;
  final audio -14.06 LUFS / -2.58 dBTP,
  encoded master -14.06 LUFS / -2.60 dBTP,
  review clip -14.06 LUFS / -2.60 dBTP).
Review clip: cuba-review-v29.mp4 (in package, size below), 960x540 30fps.
Opening clip: cuba-opening-v29.mp4 first 14s, 960x540 30fps.
Build: build/build_v29.py + build/assemble_v29.py + build/package_v29.py.
  DEM mosaic rebuilt from AWS Terrain Tiles terrarium z10 tiles x270-301
  y443-455 (auto-rebuild in build_v29 if /tmp cleared).
Changed vs v28 (Claude v28 ONE item): native continuous 30fps render
  (no duplicated/interpolated frames, no 9-state sampling), eased 1.4s
  transitions + eased 0.6s crossfades, continuous subpixel push-in,
  end-card tail eased back out over 10s (v28 jump+freeze removed);
  clips at 30fps; README, MANIFEST-v29, proof with fps lesson (section 14),
  timings-v29, FPS-CHECK-v29, Claude v28 verdict whole.
Unchanged vs v28, not in package: frames-full 30/30 + animation-states
  90/90 byte-identical (md5-verified); all other v28 files stay in repo.
  No zero-byte file in package (verified below).

Package files (size bytes):

      3914  CLAUDE-VERDICT-V28-SVALBARD-V2-2026-12-23.md
      1508  FPS-CHECK-v29.md
      9728  PREVIOUS-LEARNINGS-PROOF.md
      2342  README.md
   2407704  cuba-opening-v29.mp4
  23066771  cuba-review-v29.mp4
      3448  timings-v29.json

Total package files excluding this manifest: 7
Zero-byte files: none (verified).
