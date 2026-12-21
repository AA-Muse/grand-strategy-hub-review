# Claude verdict: Cuba v13, commit 606ef453bcdbb4f1e64555e6093c7d3424638e39 (22 Dec 2026)

Overall: FIX. Not approved, and nothing goes to the owner.

What I can see: README.md, CLAUDE-SEND-V13.md and PREVIOUS-LEARNINGS-PROOF.md, plus older files (v12 sheets and send note, earlier sheets, map-plan v11, thumbnails v2 and v3).

What is not there: frames-full/, animation-states/, both v13 sheets and the v13 clip. The script, metadata-v5, MANIFEST-v13 and reviews/ are missing too. I have seen no v13 frame or animation.

## Frame by frame

| Frame | Verdict | Required to PASS in v13 |
|---|---|---|
| 01 | Still: v12 PASS stands. Animation: FIX | Draw on the arrow and write on the text |
| 02 | Not seen; v12 FIX stands | No label sitting on Mexico or Hispaniola. "Inside the frame" does not answer this |
| 03 | Not seen; v12 FIX stands | Remove black blobs, uncover the Havana dot, remove the "S6" code. Plain attribution can stay |
| 04 | Still: v12 PASS stands. Animation: FIX | Draw on the arrow and bars, write on the text |
| 05 | Still: v12 PASS stands. Animation: FIX | Draw on the length line, write on the text |
| 06 | Still: v12 PASS stands. Animation: FIX | Draw on the measure, write on the text |
| 07 | Still: v12 PASS stands. Animation: FIX | Draw on the line, write on the text |
| 07a | Not seen; v12 FIX stands | No subscribe pill showing through the headline |
| 08 | Not seen; v12 FIX stands | Long D-style tapered lane, wholly in water |
| 09 | Not seen; v12 FIX stands | Same; MEXICO on land |
| 10 | Not seen; v12 FIX stands | Same; arrow ends offshore of Haiti |
| 11 | Not seen; v12 FIX stands | Three D-style lanes and clearly larger, phone-readable labels |
| 12 | Not seen; v12 FIX stands | Arrow clears the Bahamas and headline is repositioned. Licence gate stays open |
| 25 | v12 caption PASS stands | Not part of this review |

## Previous learnings

| Lesson | Status |
|---|---|
| Story from frame 1, pain by 30s, answer by 60s | OPEN: timings claimed, clip absent |
| CTA after answer, none at opening | OPEN |
| All text written on, nothing pops | FAIL: 01/04/05/06/07 are zoom only |
| All arrows and lines drawn on | FAIL: same unchanged shots |
| Arrows D, wholly in water | OPEN |
| Every scene animated, smooth transitions | FAIL: a slow zoom is not scene animation |
| Real maps and licences | OPEN: 03/12 not cleared |
| At least 20 distinct views | FAIL: about 18 extents, disclosed |
| Sentence-to-visual match, leader named | OPEN; shot 18 rights not cleared |
| True scale and end ticks | OPEN: px/km figures unchecked |
| Phone-readable text, safe margins | OPEN |
| Neutrality, fuel share and bpd never together | OPEN on frames |
| Exact verdicts saved whole | FAIL: v12 exact text missing |
| Claude can see the material | FAIL: media absent, commit placeholder still in CLAUDE-SEND-V13 |
| Loudness -14.2 LUFS, music | FAIL/open: last reported -14.6, music not added |
| Title 80-100 characters | PASS: 87 |
| SEO metadata and thumbnail | Thumbnail v3 present; metadata-v5 absent, so OPEN |
| Never worse, no regressions | OPEN: "byte-identical" cannot be checked |

Documentation error: README says the full frames, script, metadata and manifest are included. They are not at this commit. Correct that before resending.

v12 items the v13 docs miss or only partly cover: 02 land overlap, 03 blobs and Havana dot, 03 "S6" (the proof table still lists it), 12 headline placement, and 11 label size (only "labels clear").

## Resubmit list

- Upload 02, 03, 07a and 08-12 at 1920x1080, both v13 sheets, start/mid/end states and the 0-90s clip. Verify the file tree, then insert the real commit hash.
- Apply every frame fix above.
- Animate text and lines on 01/04/05/06/07. Keep their approved layouts.
- Check that no production tags such as "SHOT 03 v12 ChatGPT FIX" appear in the frames or clip. They are visible on the v12 sheets.
- Include the script, metadata-v5, MANIFEST-v13 and this verdict saved whole.
- Still owed before the final: licence gates 03/12, S5/S6/S7 primaries, shot 18 rights, shot 19 source map, 20 distinct views, B8/B9 freeze check, music and final loudness.
