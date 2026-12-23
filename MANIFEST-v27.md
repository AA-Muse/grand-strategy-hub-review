# Cuba v27 manifest

Master (local workspace, NOT in review package):
  build/full-v27/cuba-full-v27.mp4
  97704836 bytes, md5 002b08431958dda00b0f10ab9ab0e2fa, 1920x1080 24fps,
  308.000s encoded (timings total 308.010s), decode clean (full ffmpeg
  null decode, no errors), libx264 crf22 preset medium; audio AAC 192k
  from final audio (v14 recipe, opening pain Magnus speed130 130.3wpm
  speech ends 6.730s in master, opening VO +0.33dB matched to B1 first
  sentence, oil plate 0.40-4.12s, island dim 4.60-6.73s, pill
  6.80-7.55s held fully visible until 10.0s, crossfade 10.0-10.6s,
  B8 speed81 132.2wpm; loudnorm-linear + gain 1.79dB + limiter 0.68;
  -14.06 LUFS / -2.58 dBTP final audio, -14.06 LUFS / -2.60 dBTP
  encoded master and review clip; hook VO segment 0.4-6.73s -14.17 LUFS
  vs B1 first sentence 11.0-17.55s -15.28 LUFS; opening clip integrated
  -15.07 LUFS / -2.62 dBTP over 14s incl. music-only pill hold).
Review clip: cuba-review-v27.mp4 (in package, size below), 960x540.
Opening clip: cuba-opening-v27.mp4 first 14s, 960x540.
Build: build/build_v27.py + build/assemble_v27.py. DEM mosaic rebuilt
  from AWS Terrain Tiles terrarium z10 tiles x270-301 y443-455 after
  /tmp loss (same source/tiles as v26; sanity Turquino 1,933m).
Changed vs v26 (24 frames): 01,02,03,04,05,06,07,07a,08,09,10,11,16,17,
  19,20,21,22,23,24,25,25a,27,28 (base clean every Map frame, arrowhead
  single outline, hook plates/dim/pill hold, 07a label +30px, shot27 NYT
  plate, 16 credit text CC0->DEM relief). Byte-identical to v26 (6):
  12,13,14,15,18,26. Docs: FREEZE-CHECK-v27.md and
  PREVIOUS-LEARNINGS-PROOF.md real contents, non-zero; no zero-byte file
  in package (find -size 0 empty, verified).
Disk note: workspace quota full during build; superseded clips deleted
  to free space: review-repo-v14/cuba-full-v14.mp4 (47,598,530),
  review-repo-v15/cuba-full-v15.mp4 (101,623,958),
  review-repo-v16/cuba-full-v16.mp4 (130,632,036),
  review-repo-v24/cuba-review-v24.mp4 (22,046,209). v23/v25/v26 masters
  and all packages/frames kept; no publish input deleted.

Package files (size bytes):

      1702  CASTRO-LOC-EVIDENCE-v27.md
    300514  CASTRO-LOC-ITEM-2004672759-2026-12-23.pdf
      4555  CLAUDE-VERDICT-V26-2026-12-23.md
      5014  FREEZE-CHECK-v27.md
      5918  GEOGRAPHY-CHECKS-v27.md
      7259  PREVIOUS-LEARNINGS-PROOF.md
      3535  README.md
      4700  SOURCES-B8-SHOT19-SHOT25-v27.md
     81115  animation-states/01-end.jpg
     75802  animation-states/01-mid.jpg
     63925  animation-states/01-start.jpg
     89027  animation-states/02-end.jpg
     82899  animation-states/02-mid.jpg
     67542  animation-states/02-start.jpg
     88972  animation-states/03-end.jpg
     77874  animation-states/03-mid.jpg
     60115  animation-states/03-start.jpg
     91444  animation-states/04-end.jpg
     84068  animation-states/04-mid.jpg
     67810  animation-states/04-start.jpg
     74887  animation-states/05-end.jpg
     69552  animation-states/05-mid.jpg
     60115  animation-states/05-start.jpg
     63644  animation-states/06-end.jpg
     58035  animation-states/06-mid.jpg
     48431  animation-states/06-start.jpg
     80376  animation-states/07-end.jpg
     74861  animation-states/07-mid.jpg
     60115  animation-states/07-start.jpg
    108669  animation-states/07a-end.jpg
     93871  animation-states/07a-mid.jpg
     67841  animation-states/07a-start.jpg
     85718  animation-states/08-end.jpg
     76608  animation-states/08-mid.jpg
     63143  animation-states/08-start.jpg
     68715  animation-states/09-end.jpg
     60712  animation-states/09-mid.jpg
     47663  animation-states/09-start.jpg
     81394  animation-states/10-end.jpg
     75152  animation-states/10-mid.jpg
     64292  animation-states/10-start.jpg
     87672  animation-states/11-end.jpg
     80072  animation-states/11-mid.jpg
     66761  animation-states/11-start.jpg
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
     81297  animation-states/16-end.jpg
     75367  animation-states/16-mid.jpg
     60115  animation-states/16-start.jpg
    146615  animation-states/17-end.jpg
    141139  animation-states/17-mid.jpg
    125979  animation-states/17-start.jpg
     78702  animation-states/18-end.jpg
     74135  animation-states/18-mid.jpg
     64642  animation-states/18-start.jpg
     91030  animation-states/19-end.jpg
     83492  animation-states/19-mid.jpg
     61287  animation-states/19-start.jpg
     94506  animation-states/20-end.jpg
     85342  animation-states/20-mid.jpg
     65824  animation-states/20-start.jpg
    110620  animation-states/21-end.jpg
    103903  animation-states/21-mid.jpg
     87891  animation-states/21-start.jpg
    101562  animation-states/22-end.jpg
     94601  animation-states/22-mid.jpg
     80207  animation-states/22-start.jpg
     91774  animation-states/23-end.jpg
     84033  animation-states/23-mid.jpg
     69546  animation-states/23-start.jpg
     94180  animation-states/24-end.jpg
     85857  animation-states/24-mid.jpg
     70997  animation-states/24-start.jpg
     99075  animation-states/25-end.jpg
     88894  animation-states/25-mid.jpg
     78522  animation-states/25-start.jpg
     99191  animation-states/25a-end.jpg
     88828  animation-states/25a-mid.jpg
     70997  animation-states/25a-start.jpg
    217416  animation-states/26-end.jpg
    215146  animation-states/26-mid.jpg
    206555  animation-states/26-start.jpg
    100897  animation-states/27-end.jpg
     87338  animation-states/27-mid.jpg
     60115  animation-states/27-start.jpg
     97914  animation-states/28-end.jpg
     90577  animation-states/28-mid.jpg
     72327  animation-states/28-start.jpg
     81739  arrowhead-zooms/01-arrowhead-zoom.jpg
     99173  arrowhead-zooms/04-arrowhead-zoom.jpg
     83413  arrowhead-zooms/07a-a-arrowhead-zoom.jpg
     55685  arrowhead-zooms/07a-b-arrowhead-zoom.jpg
    109884  arrowhead-zooms/07a-c-arrowhead-zoom.jpg
     80268  arrowhead-zooms/08-arrowhead-zoom.jpg
     61904  arrowhead-zooms/09-arrowhead-zoom.jpg
     94089  arrowhead-zooms/10-arrowhead-zoom.jpg
    105305  arrowhead-zooms/11-a-arrowhead-zoom.jpg
     87135  arrowhead-zooms/11-b-arrowhead-zoom.jpg
    111628  arrowhead-zooms/11-c-arrowhead-zoom.jpg
     83229  arrowhead-zooms/17-arrowhead-zoom.jpg
     95419  arrowhead-zooms/24-arrowhead-zoom.jpg
     97687  arrowhead-zooms/25-arrowhead-zoom.jpg
    100642  arrowhead-zooms/25a-arrowhead-zoom.jpg
     96426  arrowhead-zooms/28-arrowhead-zoom.jpg
    128126  base-clean-zooms/01-base-clean-zoom.jpg
    117113  base-clean-zooms/03-base-clean-zoom.jpg
    133853  base-clean-zooms/05-base-clean-zoom.jpg
    173231  base-clean-zooms/07a-base-clean-zoom.jpg
    121824  base-clean-zooms/16-base-clean-zoom.jpg
    131256  base-clean-zooms/19-base-clean-zoom.jpg
    138324  base-clean-zooms/27-base-clean-zoom.jpg
    587402  clip-frames-sheet.jpg
     39120  clip-frames/01-at-11.5s.jpg
     39422  clip-frames/03-at-0.8s.jpg
     48437  clip-frames/03-at-10.3s.jpg
     38581  clip-frames/03-at-2.5s.jpg
     40828  clip-frames/03-at-4.0s.jpg
     43033  clip-frames/03-at-5.5s.jpg
     46155  clip-frames/03-at-7.2s.jpg
     46854  clip-frames/03-at-7.9s.jpg
     47313  clip-frames/03-at-9.9s.jpg
     37080  clip-frames/05-at-38.0s.jpg
     51061  clip-frames/07a-at-55.0s.jpg
     39731  clip-frames/16-at-132.0s.jpg
     44989  clip-frames/19-at-156.0s.jpg
     41461  clip-frames/23-at-188.0s.jpg
     39271  clip-frames/25-at-0.8s.jpg
     46670  clip-frames/25-at-10.0s.jpg
     42916  clip-frames/25-at-2.0s.jpg
     44630  clip-frames/25-at-4.0s.jpg
     45265  clip-frames/25-at-7.0s.jpg
     50429  clip-frames/27-at-252.0s.jpg
     50021  clip-frames/28-at-275.0s.jpg
    749663  contact-sheet-clean-1-v27.jpg
    877298  contact-sheet-clean-2-v27.jpg
   1712694  cuba-opening-v27.mp4
  22482582  cuba-review-v27.mp4
    269647  frames-full/01-full-1920x1080.jpg
    290849  frames-full/02-full-1920x1080.jpg
    291476  frames-full/03-full-1920x1080.jpg
    294314  frames-full/04-full-1920x1080.jpg
    257733  frames-full/05-full-1920x1080.jpg
    219156  frames-full/06-full-1920x1080.jpg
    270032  frames-full/07-full-1920x1080.jpg
    346137  frames-full/07a-full-1920x1080.jpg
    281043  frames-full/08-full-1920x1080.jpg
    223736  frames-full/09-full-1920x1080.jpg
    271035  frames-full/10-full-1920x1080.jpg
    290320  frames-full/11-full-1920x1080.jpg
    594161  frames-full/12-full-1920x1080.jpg
    763581  frames-full/13-full-1920x1080.jpg
    499599  frames-full/14-full-1920x1080.jpg
    855603  frames-full/15-full-1920x1080.jpg
    269550  frames-full/16-full-1920x1080.jpg
    606027  frames-full/17-full-1920x1080.jpg
    290895  frames-full/18-full-1920x1080.jpg
    302362  frames-full/19-full-1920x1080.jpg
    316287  frames-full/20-full-1920x1080.jpg
    401115  frames-full/21-full-1920x1080.jpg
    364756  frames-full/22-full-1920x1080.jpg
    346949  frames-full/23-full-1920x1080.jpg
    308922  frames-full/24-full-1920x1080.jpg
    319076  frames-full/25-full-1920x1080.jpg
    322286  frames-full/25a-full-1920x1080.jpg
    993615  frames-full/26-full-1920x1080.jpg
    325080  frames-full/27-full-1920x1080.jpg
    321085  frames-full/28-full-1920x1080.jpg
      6282  map-plan-v27.md
      3395  metadata-v27.md
     11257  script-v10.md
    118187  thumbnail-v3-1280x720.jpg
      3473  timings-v27.json
Total package files excluding this manifest: 182
