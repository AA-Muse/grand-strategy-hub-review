# Cuba v26 manifest

Master (local workspace, NOT in review package):
  build/full-v26/cuba-full-v26.mp4
  98716607 bytes, md5 3acc163ef0b100c7dc98bc8690e1610f, 1920x1080 24fps,
  305.583s encoded (timings total 305.610s), decode clean (full ffmpeg
  null decode, no errors), libx264 crf22 preset medium; audio AAC 192k
  from final audio (v14 recipe, opening pain Magnus speed130 130.3wpm
  speech ends 6.730s in master, pill 6.80-7.55s, B8 speed81 132.2wpm;
  loudnorm-linear + gain 1.72dB + limiter 0.68; -14.06 LUFS / -2.58 dBTP
  final audio, -14.06 LUFS / -2.61 dBTP encoded master and review clip).
Review clip: cuba-review-v26.mp4 (in package, size below), 960x540.
Opening clip: cuba-opening-v26.mp4 first 12s, 960x540.
Build: build/build_v26.py + build/assemble_v26.py. DEM mosaic rebuilt
  from AWS Terrain Tiles terrarium z10 tiles x270-301 y443-455 after
  /tmp loss (same source as v20-v24); shot20 regenerated mean abs diff
  0.0 vs v25 frame, package frame/state copies from v25 kept.
Changed vs v25: 03 opening (front, pill, thesis plates removed, base
  cleaned), 01/04/07a/08/09/10/11/17/24/25/25a/28 arrowheads (25 also
  grey + timed plates), 19 Guanajay/clean base, 23 credit 250px left,
  timings/order (03,01,02,04...), docs, LOC PDF. Unchanged frames
  byte-identical: 02,05,06,07,12,13,15,16,18,26,27; 14/20/21/22 copies.
Disk note: quota full during packaging; superseded v24 master
  build/full-v24/cuba-full-v24.mp4 deleted (v23/v25/v26 masters, all
  packages/frames kept); rejected opening VO takes deleted.

Package files (size bytes):
      1677  CASTRO-LOC-EVIDENCE-v26.md
    300514  CASTRO-LOC-ITEM-2004672759-2026-12-23.pdf
      5302  CLAUDE-VERDICT-V25-2026-12-23.md
         0  FREEZE-CHECK-v26.md
      5584  GEOGRAPHY-CHECKS-v26.md
         0  PREVIOUS-LEARNINGS-PROOF.md
      1987  README.md
      4296  SOURCES-B8-SHOT19-SHOT25-v26.md
     84540  animation-states/01-end.jpg
     79038  animation-states/01-mid.jpg
     67647  animation-states/01-start.jpg
     85727  animation-states/02-end.jpg
     79557  animation-states/02-mid.jpg
     64194  animation-states/02-start.jpg
     87706  animation-states/03-end.jpg
     78369  animation-states/03-mid.jpg
     63879  animation-states/03-start.jpg
     93917  animation-states/04-end.jpg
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
    110563  animation-states/07a-end.jpg
     97115  animation-states/07a-mid.jpg
     72191  animation-states/07a-start.jpg
     88679  animation-states/08-end.jpg
     79577  animation-states/08-mid.jpg
     66463  animation-states/08-start.jpg
     69236  animation-states/09-end.jpg
     61084  animation-states/09-mid.jpg
     47997  animation-states/09-start.jpg
     85850  animation-states/10-end.jpg
     79698  animation-states/10-mid.jpg
     69139  animation-states/10-start.jpg
     86173  animation-states/11-end.jpg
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
    146838  animation-states/17-end.jpg
    141139  animation-states/17-mid.jpg
    125979  animation-states/17-start.jpg
     78702  animation-states/18-end.jpg
     74135  animation-states/18-mid.jpg
     64642  animation-states/18-start.jpg
     93448  animation-states/19-end.jpg
     85892  animation-states/19-mid.jpg
     64121  animation-states/19-start.jpg
     93502  animation-states/20-end.jpg
     84245  animation-states/20-mid.jpg
     64693  animation-states/20-start.jpg
     76026  animation-states/21-end.jpg
     68327  animation-states/21-mid.jpg
     48819  animation-states/21-start.jpg
     72082  animation-states/22-end.jpg
     64862  animation-states/22-mid.jpg
     48081  animation-states/22-start.jpg
     92104  animation-states/23-end.jpg
     84366  animation-states/23-mid.jpg
     69966  animation-states/23-start.jpg
     92583  animation-states/24-end.jpg
     84125  animation-states/24-mid.jpg
     69189  animation-states/24-start.jpg
     98779  animation-states/25-end.jpg
     88609  animation-states/25-mid.jpg
     78148  animation-states/25-start.jpg
     97723  animation-states/25a-end.jpg
     87178  animation-states/25a-mid.jpg
     69189  animation-states/25a-start.jpg
    217416  animation-states/26-end.jpg
    215146  animation-states/26-mid.jpg
    206555  animation-states/26-start.jpg
     95822  animation-states/27-end.jpg
     85794  animation-states/27-mid.jpg
     66603  animation-states/27-start.jpg
    101007  animation-states/28-end.jpg
     94027  animation-states/28-mid.jpg
     76281  animation-states/28-start.jpg
     97203  arrowhead-zooms/01-arrowhead-zoom.jpg
    117376  arrowhead-zooms/04-arrowhead-zoom.jpg
     64106  arrowhead-zooms/07a-arrowhead-zoom.jpg
     52245  arrowhead-zooms/08-arrowhead-zoom.jpg
     62952  arrowhead-zooms/09-arrowhead-zoom.jpg
    107198  arrowhead-zooms/10-arrowhead-zoom.jpg
    102656  arrowhead-zooms/11-arrowhead-zoom.jpg
     86493  arrowhead-zooms/17-arrowhead-zoom.jpg
     97101  arrowhead-zooms/24-arrowhead-zoom.jpg
    115632  arrowhead-zooms/25-arrowhead-zoom.jpg
    102808  arrowhead-zooms/25a-arrowhead-zoom.jpg
    112456  arrowhead-zooms/28-arrowhead-zoom.jpg
    486124  clip-frames-sheet.jpg
    175693  clip-frames/01-at-3.0s.jpg
    190323  clip-frames/03-at-0.8s.jpg
    180450  clip-frames/03-at-6.0s.jpg
    184418  clip-frames/03-at-7.2s.jpg
    216001  clip-frames/03-at-7.9s.jpg
    180873  clip-frames/10-at-3.0s.jpg
    203458  clip-frames/19-at-0.8s.jpg
    197817  clip-frames/19-at-3.0s.jpg
    219596  clip-frames/23-at-0.8s.jpg
    209618  clip-frames/23-at-3.0s.jpg
    186147  clip-frames/25-at-0.8s.jpg
    210038  clip-frames/25-at-10.0s.jpg
    183744  clip-frames/25-at-2.0s.jpg
    188720  clip-frames/25-at-4.0s.jpg
    191090  clip-frames/25-at-7.0s.jpg
    207279  clip-frames/25a-at-3.0s.jpg
    217249  clip-frames/28-at-3.0s.jpg
    758926  contact-sheet-clean-1-v26.jpg
    875137  contact-sheet-clean-2-v26.jpg
   1498970  cuba-opening-v26.mp4
  22350428  cuba-review-v26.mp4
    285443  frames-full/01-full-1920x1080.jpg
    290522  frames-full/02-full-1920x1080.jpg
    298323  frames-full/03-full-1920x1080.jpg
    311054  frames-full/04-full-1920x1080.jpg
    282567  frames-full/05-full-1920x1080.jpg
    227762  frames-full/06-full-1920x1080.jpg
    298249  frames-full/07-full-1920x1080.jpg
    359759  frames-full/07a-full-1920x1080.jpg
    296430  frames-full/08-full-1920x1080.jpg
    231282  frames-full/09-full-1920x1080.jpg
    294778  frames-full/10-full-1920x1080.jpg
    297639  frames-full/11-full-1920x1080.jpg
    594161  frames-full/12-full-1920x1080.jpg
    763581  frames-full/13-full-1920x1080.jpg
    499599  frames-full/14-full-1920x1080.jpg
    855603  frames-full/15-full-1920x1080.jpg
    298958  frames-full/16-full-1920x1080.jpg
    606680  frames-full/17-full-1920x1080.jpg
    290895  frames-full/18-full-1920x1080.jpg
    316601  frames-full/19-full-1920x1080.jpg
    316230  frames-full/20-full-1920x1080.jpg
    291225  frames-full/21-full-1920x1080.jpg
    267362  frames-full/22-full-1920x1080.jpg
    352333  frames-full/23-full-1920x1080.jpg
    314294  frames-full/24-full-1920x1080.jpg
    325483  frames-full/25-full-1920x1080.jpg
    327372  frames-full/25a-full-1920x1080.jpg
    993615  frames-full/26-full-1920x1080.jpg
    323449  frames-full/27-full-1920x1080.jpg
    340545  frames-full/28-full-1920x1080.jpg
      4542  map-plan-v26.md
      3288  metadata-v26.md
      9955  script-v9.md
    118187  thumbnail-v3-1280x720.jpg
      3254  timings-v26.json
Total package files excluding this manifest: 167
