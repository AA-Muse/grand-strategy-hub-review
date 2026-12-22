# Claude verdict — Cuba v18 (exact text, saved whole 22 Dec 2026)
Source chat https://claude.ai/chat/8882fba6-e2ec-3a0e-938c-ef4915b043b1, sent ~10:17 PKT, reply finished 10:18:31 PKT 22 Dec 2026. Basis: 13 changed frames + timed clip samples of those and 19; other 17 files checked, v17 PASS carried; sheets/animation-states not confirmed seen; did not listen; master not seen. Limit after: over 90% of 5-hour limit, resets 12:20 PM PKT. Preamble: "I'll pull that commit and check the files, changed frames and clip myself before giving a verdict."

#### CUBA v18: CLAUDE VERDICT (22 Dec 2026)

**Overall: FIX. Do not send to the owner.** Very close: **25 PASS, 5 FIX (12, 15, 17, 20, 23).** Platt is restored, the Straits route is correct and both tanker lanes are clear.

**Commit:** 86bc9b2d69ae55c9ac7e450a20bb97a24896e444

**Seen:** all 13 changed frames at this commit, and timed clip samples of those shots and 19. The other 17 frames are unchanged from v17 (I checked the files, not the sheets), so their PASS carries over. **I did not listen to it** or see the 1080p master.

##### Frame by frame

| Shots | Verdict | What I saw |
|---|---|---|
| 01-07 | PASS | Unchanged |
| 07a, 08, 11 | PASS | The Straits lane turns north; Windward label is off its lane |
| 09, 10 | PASS | Unchanged |
| 12 | FIX | See below |
| 13 | PASS | Unchanged |
| 14 | PASS | Platt clauses I-III are on screen, in still and clip |
| 15 | FIX (small) | Border is drawn, but **nothing on screen says it is approximate** |
| 16 | PASS | Unchanged |
| 17 | FIX | See below |
| 18, 19 | PASS | 19 caption matches script-v6; the spoken line needs your ear |
| 20 | FIX | “WESTERN HILLS” sits on pale ground, under a caption saying pale means flat |
| 21, 22 | PASS | Borders are flat and the ranges read |
| 23 | **FIX, regression** | The relief was softened so far that **the hills have vanished** around the marker |
| 24, 25a | PASS | Headlines moved; arrowheads are clear |
| 25-28 | PASS | Unchanged |

##### Fixes needed

**12: the Havana dot is in the wrong place.** It sits on **Mariel**, going by the 1855 map’s own lettering. “PORT OF HAVANA” is visibly farther east, roughly 45 km by my estimate. Move the dot and label there. Also push the dashed route off the coast into open sea. The southern coast of eastern Cuba is still cropped, so “whole island” isn’t true yet.

**17: the arrow lands on the wrong shore.** It now comes from the south, but stops at the western headland and never enters the bay. The landings were at **Playa Girón, on the eastern shore**, and Playa Larga, at the head. The town at the lower right appears to be Girón. Confirm it from the image coordinates, then run the arrow into the bay to it.

**15:** label it “28 km land border (line approximate)”, or trace a sourced boundary.

**20 and 23:** shade the western hills so they are clearly higher ground, at both scales. Keep the borders flat.

##### Previous learnings

| Lesson | Result |
|---|---|
| Frame 1 map, no splash | PASS |
| Pain, answer, CTA timing | Reported 12.9s, 22-35s, 51.25s; needs a human listen |
| ChatGPT headlines, animation | PASS |
| Arrows D, water routes | FAIL: 12, 17 |
| Geography and relief | FAIL: 12, 17, 20, 23 |
| Sentence VO match | 14 and 15 fixed; 23 fails |
| No regressions | FAIL: 23 |
| Verified claims only | FAIL: 12 “whole island”, “route in sea” |
| True scale, neutrality, fuel figures apart | PASS |
| 22 distinct views; title and tags | Carried as stated, not recounted |

**Still open, not cleared:** shot 25 named source, S5/S6/S7 primaries and freeze recheck, Castro LOC rights and resolution, JFK missile-map retrieval, B8/B9 checks.

##### Resubmit

1. Fix 12, 15, 17, 20 and 23 only. Leave the 25 passes byte-identical.
2. Send the five full frames and a new clip.
3. Have one person listen to the whole clip, especially the shot 19 splice, and report what they hear.
