# Cuba v25 manifest

Master (local workspace, NOT in review package):
  build/full-v25/cuba-full-v25.mp4
  100168165 bytes, md5 bb2e61a9b79106c5718f9de11c995a4e, 1920x1080 24fps,
  306.500s encoded (timings total 306.519s), decode clean (full ffmpeg
  null decode, no errors), libx264 crf22 preset medium, rendered from
  the same source 9-state sets as v24; audio AAC 192k from final audio
  (v14 recipe, B8 splice vo-v8, loudnorm-linear + gain 2.29dB +
  limiter 0.77; -14.00 LUFS / -2.99 dBTP final audio).
Review clip: cuba-review-v25.mp4 22472901 bytes (<24MB),
  md5 33ce056f9f90369c415e9fdbe3179b4b, 960x540, 306.500s,
  -14.00 LUFS / -2.90 dBTP measured on encoded clip.
Build: build/assemble_v25.py + build/render_v25_video.py (audio first,
  then video render from /tmp/cuba-v24-states + PASS states).
VO B8: Magnus speed81 build/vo-v8/s25-new-speed81.mp3 37w/16.796s=
  132.2 wpm; speed75 take 18.669s=118.9 wpm rejected; spliced
  build/vo-v8/s25-v8.mp3 (first 11.53s unchanged + new take).
Changed vs v24 (cmp verified): NO picture changes — 30/30 frames,
  90/90 animation-states, both contact sheets, thumbnail byte-identical.
  Only B8 audio, timings (25 +4.847s, 26/27/28 shift, total 306.519s),
  clip + clip-frames (regenerated from v25 master, same offsets), docs.
  Castro photographer not credited; LOC condition still open.
Disk note: quota hit during build; superseded Cuba masters v19-v22
  deleted to free space (v23/v24/v25 masters kept).

Package files (size bytes):
      1072  CASTRO-LOC-EVIDENCE-v25.md
      4059  CLAUDE-RULINGS-V24.md
      1310  CLAUDE-SEND-V25.md
      3075  CLAUDE-VERDICT-V24-ATTEMPT-2026-12-23.md
      4553  GEOGRAPHY-CHECKS-v25.md
      1478  PREVIOUS-LEARNINGS-PROOF.md
      1966  README.md
      4170  SOURCES-B8-SHOT19-SHOT25-v24.md
    470060  clip-frames-sheet.jpg
    762830  contact-sheet-clean-1-v25.jpg
    842615  contact-sheet-clean-2-v25.jpg
  22472901  cuba-review-v25.mp4
      4200  map-plan-v25.md
      3217  metadata-v25.md
      9461  script-v8.md
    118187  thumbnail-v3-1280x720.jpg
      3632  timings-v25.json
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
     78702  animation-states/18-end.jpg
     74135  animation-states/18-mid.jpg
     64642  animation-states/18-start.jpg
     96055  animation-states/19-end.jpg
     88505  animation-states/19-mid.jpg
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
     91567  animation-states/23-end.jpg
     84430  animation-states/23-mid.jpg
     69938  animation-states/23-start.jpg
     92392  animation-states/24-end.jpg
     84125  animation-states/24-mid.jpg
     69189  animation-states/24-start.jpg
     99786  animation-states/25-end.jpg
     88118  animation-states/25-mid.jpg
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
    157178  clip-frames/18-at-0.8s.jpg
    148339  clip-frames/18-at-3.0s.jpg
    210822  clip-frames/19-at-0.8s.jpg
    204462  clip-frames/19-at-3.0s.jpg
    218536  clip-frames/23-at-0.8s.jpg
    208677  clip-frames/23-at-3.0s.jpg
    205556  clip-frames/25-at-0.8s.jpg
    207446  clip-frames/25-at-3.0s.jpg
    671693  clip-frames/25-at-end.jpg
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
    290895  frames-full/18-full-1920x1080.jpg
    328141  frames-full/19-full-1920x1080.jpg
    316230  frames-full/20-full-1920x1080.jpg
    291225  frames-full/21-full-1920x1080.jpg
    267362  frames-full/22-full-1920x1080.jpg
    350102  frames-full/23-full-1920x1080.jpg
    314048  frames-full/24-full-1920x1080.jpg
    328037  frames-full/25-full-1920x1080.jpg
    327079  frames-full/25a-full-1920x1080.jpg
    993615  frames-full/26-full-1920x1080.jpg
    323449  frames-full/27-full-1920x1080.jpg
    340683  frames-full/28-full-1920x1080.jpg
