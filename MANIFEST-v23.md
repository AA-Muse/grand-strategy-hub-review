# Cuba v23 manifest

Master (local workspace, >24MB, NOT in review package):
  build/full-v23/cuba-full-v23.mp4
  94402993 bytes, md5 75e84adeb6645d054503944abad0700a, 1920x1080 24fps,
  296.333s, decode clean (full ffmpeg null decode, no errors),
  libx264 crf22 preset medium, rendered ONCE from source frames/segments
  (every frame rendered fresh from the 9-state sets; no master video
  decoded or re-encoded),
  audio AAC stream-copied from v22 master (stream md5
  a2884230381b2177e3f1b2b43dba154f, identical v22/v23/review clip),
  -14.21 LUFS / -2.17 dBTP (loudnorm measure on review clip, same audio).
Review clip: cuba-review-v23.mp4 19135963 bytes (<24MB),
  md5 f2c4c0e0a3e9d328fc91b805674910df, 960x540, 296.333s,
  -14.21 LUFS / -2.17 dBTP.
Build: build/build_v23.py + build/assemble_v23.py (workspace). Regenerate:
  fetch terrarium z10 tiles x270-301 y443-455 to a mosaic at
  /tmp/dem/mosaic.npy, then python3 build/build_v23.py, then
  python3 build/assemble_v23.py.
Shot 20 sea lines removed (the one change vs v22): DEM-only land kept
  from v22; sea flattened to the base map's clean navy gradient + faint
  graticule, DEM land (incl. NE neighbour islands) under the same
  land_mask, coastline outline redrawn (build_v23.py shot 20). Frame
  frames-full/20-full-1920x1080.jpg md5 a323a4c9e2836321b946763b09a78026.
  Sampled evidence GEOGRAPHY-CHECKS-v23.md (sea samples where arcs were
  now clean sea row colour; land samples identical v22/v23).
Diff vs v22 package (cmp verified): only frame 20, animation-states
  20-start/mid/end, contact-sheet-clean-2-v23 (shot-20 cell; adjacent
  cells 17/23 JPEG-block bleed max pixel diff 2/4, all other cells
  pixel-identical), clip, clip-frames (all re-extracted from the v23
  encode; only shot-20 content changed) and docs differ; 29/30 frames,
  87/90 states and sheet 1 content byte-identical.
  (Regenerated 14/21/22 frames differ from package as in v21/v22; package
  copies kept, video PASS-derived — assemble diffs outside plates 0.0.)
Clip frames (from the ENCODED master, 1920x1080): clip-frames/
  14-at-0.8s.jpg (t=97.637), 14-at-3.0s.jpg (t=99.837),
  20-at-0.8s.jpg (t=166.516), 20-at-3.0s.jpg (t=168.716),
  20-at-end.jpg (t=171.5, settled before crossfade),
  21-at-0.8s.jpg (t=173.17), 21-at-3.0s.jpg (t=175.37),
  22-at-0.8s.jpg (t=180.46), 22-at-3.0s.jpg (t=182.66);
  clip-frames-sheet.jpg contact sheet (14/20/21/22). Visual check:
  shot 20 sea clean, no dark broken arcs, terrain identical across the
  three frames, plates write on; 21/22 terrain identical, no
  embossing/melt; 14 plates write on over PASS frame.
Verdicts in package: CLAUDE-VERDICT-V15..V20 +
  CLAUDE-VERDICT-V21-EARLIER-COMMIT.md (exact whole; incomplete-commit
  verdict, NOT a verdict on complete v21 fb7b2bff — see README.md).
Package files (size bytes):
      2509  CLAUDE-SEND-V23.md
      6428  CLAUDE-VERDICT-V15.md
      4899  CLAUDE-VERDICT-V16.md
      4386  CLAUDE-VERDICT-V17.md
      3929  CLAUDE-VERDICT-V18.md
      3299  CLAUDE-VERDICT-V19.md
      3496  CLAUDE-VERDICT-V20.md
      5078  CLAUDE-VERDICT-V21-EARLIER-COMMIT.md
     10311  GEOGRAPHY-CHECKS-v23.md
      2465  PREVIOUS-LEARNINGS-PROOF.md
      3443  README.md
     84486  animation-states/01-end.jpg
     79038  animation-states/01-mid.jpg
     67647  animation-states/01-start.jpg
     85727  animation-states/02-end.jpg
     79557  animation-states/02-mid.jpg
     64194  animation-states/02-start.jpg
     96386  animation-states/03-end.jpg
     87708  animation-states/03-mid.jpg
     66603  animation-states/03-start.jpg
     93861  animation-states/04-end.jpg
     86445  animation-states/04-mid.jpg
     70421  animation-states/04-start.jpg
     79636  animation-states/05-end.jpg
     75093  animation-states/05-mid.jpg
     66603  animation-states/05-start.jpg
     70984  animation-states/06-end.jpg
     65439  animation-states/06-mid.jpg
     56026  animation-states/06-start.jpg
     85965  animation-states/07-end.jpg
     80785  animation-states/07-mid.jpg
     66603  animation-states/07-start.jpg
    110144  animation-states/07a-end.jpg
     97115  animation-states/07a-mid.jpg
     72191  animation-states/07a-start.jpg
     88625  animation-states/08-end.jpg
     79577  animation-states/08-mid.jpg
     66463  animation-states/08-start.jpg
     69191  animation-states/09-end.jpg
     61084  animation-states/09-mid.jpg
     47997  animation-states/09-start.jpg
     85738  animation-states/10-end.jpg
     79698  animation-states/10-mid.jpg
     69139  animation-states/10-start.jpg
     85956  animation-states/11-end.jpg
     78384  animation-states/11-mid.jpg
     65077  animation-states/11-start.jpg
    140954  animation-states/12-end.jpg
    129411  animation-states/12-mid.jpg
    107619  animation-states/12-start.jpg
    177689  animation-states/13-end.jpg
    171595  animation-states/13-mid.jpg
    158362  animation-states/13-start.jpg
    131614  animation-states/14-end.jpg
    124080  animation-states/14-mid.jpg
    108832  animation-states/14-start.jpg
    202312  animation-states/15-end.jpg
    196718  animation-states/15-mid.jpg
    186746  animation-states/15-start.jpg
     87511  animation-states/16-end.jpg
     81365  animation-states/16-mid.jpg
     66603  animation-states/16-start.jpg
    146774  animation-states/17-end.jpg
    141139  animation-states/17-mid.jpg
    125979  animation-states/17-start.jpg
     85216  animation-states/18-end.jpg
     80654  animation-states/18-mid.jpg
     71165  animation-states/18-start.jpg
     90877  animation-states/19-end.jpg
     84413  animation-states/19-mid.jpg
     66996  animation-states/19-start.jpg
     93502  animation-states/20-end.jpg
     84245  animation-states/20-mid.jpg
     64693  animation-states/20-start.jpg
     76026  animation-states/21-end.jpg
     68327  animation-states/21-mid.jpg
     48819  animation-states/21-start.jpg
     72082  animation-states/22-end.jpg
     64862  animation-states/22-mid.jpg
     48081  animation-states/22-start.jpg
     90943  animation-states/23-end.jpg
     83042  animation-states/23-mid.jpg
     69938  animation-states/23-start.jpg
     92392  animation-states/24-end.jpg
     84125  animation-states/24-mid.jpg
     69189  animation-states/24-start.jpg
     92137  animation-states/25-end.jpg
     83021  animation-states/25-mid.jpg
     61825  animation-states/25-start.jpg
     97627  animation-states/25a-end.jpg
     87178  animation-states/25a-mid.jpg
     69189  animation-states/25a-start.jpg
    217416  animation-states/26-end.jpg
    215146  animation-states/26-mid.jpg
    206555  animation-states/26-start.jpg
     95822  animation-states/27-end.jpg
     85794  animation-states/27-mid.jpg
     66603  animation-states/27-start.jpg
    101040  animation-states/28-end.jpg
     94027  animation-states/28-mid.jpg
     76281  animation-states/28-start.jpg
    419541  clip-frames-sheet.jpg
    326144  clip-frames/14-at-0.8s.jpg
    304060  clip-frames/14-at-3.0s.jpg
    202296  clip-frames/20-at-0.8s.jpg
    200489  clip-frames/20-at-3.0s.jpg
    197992  clip-frames/20-at-end.jpg
    171150  clip-frames/21-at-0.8s.jpg
    158928  clip-frames/21-at-3.0s.jpg
    160163  clip-frames/22-at-0.8s.jpg
    143572  clip-frames/22-at-3.0s.jpg
    762830  contact-sheet-clean-1-v23.jpg
    837704  contact-sheet-clean-2-v23.jpg
  19135963  cuba-review-v23.mp4
    285130  frames-full/01-full-1920x1080.jpg
    290522  frames-full/02-full-1920x1080.jpg
    325622  frames-full/03-full-1920x1080.jpg
    310950  frames-full/04-full-1920x1080.jpg
    282567  frames-full/05-full-1920x1080.jpg
    227762  frames-full/06-full-1920x1080.jpg
    298249  frames-full/07-full-1920x1080.jpg
    359052  frames-full/07a-full-1920x1080.jpg
    296261  frames-full/08-full-1920x1080.jpg
    231373  frames-full/09-full-1920x1080.jpg
    294284  frames-full/10-full-1920x1080.jpg
    297061  frames-full/11-full-1920x1080.jpg
    594161  frames-full/12-full-1920x1080.jpg
    763581  frames-full/13-full-1920x1080.jpg
    499599  frames-full/14-full-1920x1080.jpg
    855603  frames-full/15-full-1920x1080.jpg
    298958  frames-full/16-full-1920x1080.jpg
    606610  frames-full/17-full-1920x1080.jpg
    324613  frames-full/18-full-1920x1080.jpg
    312319  frames-full/19-full-1920x1080.jpg
    316230  frames-full/20-full-1920x1080.jpg
    291225  frames-full/21-full-1920x1080.jpg
    267362  frames-full/22-full-1920x1080.jpg
    348484  frames-full/23-full-1920x1080.jpg
    314048  frames-full/24-full-1920x1080.jpg
    309174  frames-full/25-full-1920x1080.jpg
    327079  frames-full/25a-full-1920x1080.jpg
    993615  frames-full/26-full-1920x1080.jpg
    323449  frames-full/27-full-1920x1080.jpg
    340683  frames-full/28-full-1920x1080.jpg
      3623  map-plan-v23.md
      3215  metadata-v23.md
      8970  script-v6.md
    118187  thumbnail-v3-1280x720.jpg
      2716  timings-v23.json
