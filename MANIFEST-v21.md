# Cuba v21 manifest

Master (local workspace, >24MB, NOT in review package):
  build/full-v21/cuba-full-v21.mp4
  94850772 bytes, md5 1d3a909ea01089237182960dc2243fcc, 1920x1080 24fps,
  296.333s, decode clean (full ffmpeg null decode, no errors),
  libx264 crf22 preset medium, rendered ONCE from source frames/segments
  (every frame rendered fresh from the 9-state sets; no master video
  decoded or re-encoded — Claude v20 resubmit note),
  audio AAC stream-copied from v20 master (stream md5
  a2884230381b2177e3f1b2b43dba154f, identical v20/v21/review clip),
  -14.21 LUFS / -2.17 dBTP (loudnorm measure on review clip, same audio).
Review clip: cuba-review-v21.mp4 19137012 bytes (<24MB),
  md5 e82475c1a2bbd0d3910fc3f519cb93d4, 960x540, 296.333s,
  -14.21 LUFS / -2.17 dBTP.
Build: build/build_v21.py + build/assemble_v21.py (workspace). Regenerate:
  fetch terrarium z10 tiles x270-301 y443-455 to a mosaic at
  /tmp/dem/mosaic.npy (method in build_v21.py), then
  python3 build/build_v21.py, then python3 build/assemble_v21.py.
  Regenerated frames/states cmp-identical to v20 package except 14
  (Platt raster), 20, 21, 22, 23; package copies byte-identical to v20
  except frames 20/23 and states 20/23 start/mid/end (28 frames + 84
  states identical, cmp verified). Contact sheet 1 byte-identical to v20.
21/22 video provenance (Claude v20 fix): built on the approved 1920x1080
  PASS frame's own map. Plate/marker rectangles inpainted by Laplace
  diffusion from the PASS frame's surrounding pixels; exact plates/marker
  write on over that terrain (1.4s write-on steps, marker timing, 1.04 slow
  push, 0.6s crossfade in, no 21->22 blend — same timing as approved
  states; under-plate terrain during write-on is inpainted, stated in
  README). Native 1080p; no regenerated base, no melt/crossfade into the
  PASS frame, no review-clip upscale. Shot 14 same PASS-frame method
  (regenerated Platt raster differs from PASS frame; end state = PASS).
  Pre-encode state diffs vs PASS frame outside plate/marker rectangles:
  mean 0.0, max 0, 0% px >10 (states 0/4/8, shots 14/21/22).
  Video-frame check as Claude prescribed (frames extracted from the encoded
  master at 0.8s and 3s into each shot, visually inspected full-size and
  diffed vs PASS frame outside plate/marker rectangles; 3s slow-push
  compensated by inverse zoom, residual = encode/JPEG/resampling noise):
  21 start mean 1.325 (1.33% px >10); 21 at 0.8s mean 1.321 (1.29%);
  21 at 3s mean 2.545 (3.33%); 21 at 3s vs expected pushed PASS state
  mean 1.606 (2.62%).
  22 start mean 1.172 (1.07%); 22 at 0.8s mean 1.174 (1.07%);
  22 at 3s mean 2.595 (3.29%); 22 at 3s vs expected pushed PASS state
  mean 1.578 (3.60%).
  Same check on the v20 master at 0.8s (the regression): 21 mean 6.35
  (18.86% px >10), 22 mean 4.71 (14.08%) — embossed regenerated base.
  Visual: v21 0.8s/3s frames show the same smooth approved terrain as the
  PASS stills, labels writing on, no embossing, no melt, no ridge borders
  appearing/fading.
20/23: see README + GEOGRAPHY-CHECKS-v21.md (20 label in sea + leader,
  stronger island-wide DEM rule, plain pale sampled; 23 DEM-only land,
  province border layer removed entirely, bands gone; terrain-tile/SRTM
  credit on screen both shots, full required attribution in
  metadata-v21.md description).
Quota note: workspace disk quota was full during the build; master was
  encoded to /tmp and copied into build/full-v21/ once space freed.
  Package frames/states identical to v20 are hardlinks to the v20 files
  (same content; upload reads content, not inodes).

Package files (size bytes):
       2774  CLAUDE-SEND-V21.md
       6428  CLAUDE-VERDICT-V15.md
       4899  CLAUDE-VERDICT-V16.md
       4386  CLAUDE-VERDICT-V17.md
       3929  CLAUDE-VERDICT-V18.md
       3299  CLAUDE-VERDICT-V19.md
       3496  CLAUDE-VERDICT-V20.md
       9629  GEOGRAPHY-CHECKS-v21.md
       2815  PREVIOUS-LEARNINGS-PROOF.md
       4597  README.md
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
      99919  animation-states/20-end.jpg
      91225  animation-states/20-mid.jpg
      72498  animation-states/20-start.jpg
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
     762830  contact-sheet-clean-1-v21.jpg
     839672  contact-sheet-clean-2-v21.jpg
   19137012  cuba-review-v21.mp4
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
     362829  frames-full/20-full-1920x1080.jpg
     291225  frames-full/21-full-1920x1080.jpg
     267362  frames-full/22-full-1920x1080.jpg
     348484  frames-full/23-full-1920x1080.jpg
     314048  frames-full/24-full-1920x1080.jpg
     309174  frames-full/25-full-1920x1080.jpg
     327079  frames-full/25a-full-1920x1080.jpg
     993615  frames-full/26-full-1920x1080.jpg
     323449  frames-full/27-full-1920x1080.jpg
     340683  frames-full/28-full-1920x1080.jpg
       3294  map-plan-v21.md
       3204  metadata-v21.md
       8970  script-v6.md
     118187  thumbnail-v3-1280x720.jpg
       2749  timings-v21.json
