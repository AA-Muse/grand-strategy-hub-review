# Cuba v19 manifest

Master (local only, >24MB, NOT in review package): /tmp/cuba-full-v19.mp4
  95362318 bytes, md5 0ef92936f48df2b6314442d301341f23, 1920x1080 24fps,
  296.333s, decode clean, audio AAC stream-copied from v18 final,
  -14.21 LUFS / -2.17 dBTP (measured on review clip, same audio stream).
  Workspace quota tight: master staged in /tmp, parent copy promptly.
Review clip: cuba-review-v19.mp4 19102179 bytes (<24MB),
  md5 40c86d3b2e4ac10f3791816c69ec0fed, 960x540, 296.333s, -14.21 LUFS / -2.17 dBTP.
Build: build/build_v19.py + build/assemble_v19.py (workspace). Regenerate:
  python3 build/build_v19.py (frames/states to /tmp/cuba-v19-pkg, 9-states to
  /tmp/cuba-v19-states) then python3 build/assemble_v19.py. PASS frames/states
  in package are v18 repo copies (commit 86bc9b2) byte-identical, cmp verified.
  Shots 21/22 segments spliced from v18 review clip upscaled; shot 14 segment
  re-rendered Platt p.897 via pypdfium2 (gs absent). See README build notes.

Package files (size bytes):
      2386  CLAUDE-SEND-V19.md
      6428  CLAUDE-VERDICT-V15.md
      4899  CLAUDE-VERDICT-V16.md
      4386  CLAUDE-VERDICT-V17.md
      3929  CLAUDE-VERDICT-V18.md
      5899  GEOGRAPHY-CHECKS-v19.md
      2327  PREVIOUS-LEARNINGS-PROOF.md
      3426  README.md
    763161  contact-sheet-clean-1-v19.jpg
    829819  contact-sheet-clean-2-v19.jpg
  19102179  cuba-review-v19.mp4
      2576  map-plan-v19.md
      1029  metadata-v19.md
      8970  script-v6.md
    118187  thumbnail-v3-1280x720.jpg
      2631  timings-v19.json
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
    141027  animation-states/12-end.jpg
    129835  animation-states/12-mid.jpg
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
     85164  animation-states/20-end.jpg
     79550  animation-states/20-mid.jpg
     67553  animation-states/20-start.jpg
     76026  animation-states/21-end.jpg
     68327  animation-states/21-mid.jpg
     48819  animation-states/21-start.jpg
     72082  animation-states/22-end.jpg
     64862  animation-states/22-mid.jpg
     48081  animation-states/22-start.jpg
     84841  animation-states/23-end.jpg
     79062  animation-states/23-mid.jpg
     66886  animation-states/23-start.jpg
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
    594977  frames-full/12-full-1920x1080.jpg
    763581  frames-full/13-full-1920x1080.jpg
    499599  frames-full/14-full-1920x1080.jpg
    855603  frames-full/15-full-1920x1080.jpg
    298958  frames-full/16-full-1920x1080.jpg
    606610  frames-full/17-full-1920x1080.jpg
    324613  frames-full/18-full-1920x1080.jpg
    312319  frames-full/19-full-1920x1080.jpg
    310502  frames-full/20-full-1920x1080.jpg
    291225  frames-full/21-full-1920x1080.jpg
    267362  frames-full/22-full-1920x1080.jpg
    334635  frames-full/23-full-1920x1080.jpg
    314048  frames-full/24-full-1920x1080.jpg
    309174  frames-full/25-full-1920x1080.jpg
    327079  frames-full/25a-full-1920x1080.jpg
    993615  frames-full/26-full-1920x1080.jpg
    323449  frames-full/27-full-1920x1080.jpg
    340683  frames-full/28-full-1920x1080.jpg
