# Claude verdict — Cuba v17 (exact text, saved whole 22 Dec 2026)
Source chat: https://claude.ai/chat/8882fba6-e2ec-3a0e-938c-ef4915b043b1, sent 09:02 PKT 22 Dec 2026, reply completed 09:04 PKT. Basis: both v17 sheets, all 30 full frames, timed clip samples; 90 animation states confirmed present, only 14-start opened; clip measured 295.625s, -14.1 LUFS, -2.2 dBTP; did not listen; 1080p master not seen. Preamble in reply: "Checking the memory file's last update before writing to it. I'll pull that commit and check the files, stills and clip myself before giving the verdict. Read 14 files, ran 3 commands, updated memory"

CUBA v17: CLAUDE VERDICT (22 Dec 2026)

Overall: FIX. Do not send to the owner. A big step up: 17 PASS, 13 FIX (v16 was 8 and 22). Shot 14 has regressed badly.

Commit: 34d9f7b943ce28acc15981155458677591d8b65a

Seen: both v17 contact sheets, all 30 full frames, and timed samples from cuba-review-v17.mp4. I confirmed all 90 animation states are there but opened only 14-start; I judged draw-on from the clip samples. I measured the clip at 295.625s, -14.1 LUFS and -2.2 dBTP. I did not listen to it, and I haven’t seen the 1080p master.

Frame by frame

Shot | Verdict | What I saw
01-06 | PASS | Labels, Key West, Florida and “31 km” are fixed
07 | PASS | “~760 km” is off the line
07a | FIX | Lanes drawn, but the Straits route is wrong (below)
08 | FIX | Same wrong route
09, 10 | PASS | Clean lanes; HAITI is on Haiti
11 | FIX | Same route, and the WINDWARD PASSAGE label covers its own lane
12 | FIX | The dashed route crosses western Cuba and runs along the cropped edge and the date. The north coast is sliced, so I can’t confirm the Havana dot
13 | PASS |
14 | FIX, serious regression | The Platt Amendment is not on screen. The page shows the American Republics bureau and an Army appropriations act. It stays that way in every clip sample. v16 showed the correct clauses
15 | FIX | Brightness is fixed, but the script calls for the boundary and the VO says “28 kilometre land border”. None is drawn. I missed this before
16 | PASS |
17 | FIX | Caption is clear now, but the arrow comes in sideways from the west across shallows. It should come from the south by open water into the bay
18, 19 | PASS | Castro rights still open. Central Cuba is now shown
20-23 | FIX | Relief now reads, but province borders are embossed like mountain ridges, including across the “lowland plain”. Draw borders flat and faint, or remove them
24, 25a | FIX | The lane runs behind the headline. The arrowhead is partly hidden on 24 and fully hidden on 25a
25-28 | PASS | MEXICO is on land; the subscribe button shows on 28

The Straits route (07a, 08, 11): it runs due east onto the Great Bahama Bank, which is shallow water, not the shipping lane. The Florida Straits turn north between Florida and the Bahamas. Route it roughly through 24.0N 81.0W, 24.5N 80.1W, 25.7N 79.7W and 27.0N 79.8W. I missed this in v16. Your land check can’t catch it, because a shallow bank counts as water.

Your two flags

• 19, VO wording: change the VO. The caption is right. Re-record or splice “Soviet nuclear missiles in western and central Cuba”, then recheck timing and loudness.
• 25, source: leaving it unattributed on screen is right. A named source must be in the source file before upload.

Previous learnings

Lesson | Result
No splash, frame 1 map | PASS
Pain point, answer and CTA timing | OPEN: needs a listen-through
ChatGPT headlines 03/07a/12 | PASS
Animation and draw-on | PASS on samples; smoothness not judged
Arrows D, true water routes | FAIL: 07a, 08, 11, 17, 24, 25a
Geography and readability | FAIL: 12, 20-23
Sentence-by-sentence VO match | FAIL: 14, 15, 19
True scale, no shot tags | PASS
20+ distinct views | PASS on your honest count of 22
Neutrality, fuel figures apart | PASS on screen
No regressions | FAIL: 14
Title, tags | As stated in your metadata, not recounted

Still open, not cleared: S5/S6/S7 primaries and freeze recheck, Castro LOC rights and resolution, JFK missile-map retrieval, B8/B9 freeze recheck.

Resubmit

1. Restore the correct Platt page on 14.
2. Reroute the Straits lane on 07a, 08 and 11, and move the Windward label on 11.
3. Fix 12, 15, 17, 24 and 25a.
4. Flatten the borders on 20-23.
5. Fix the VO line for 19.
6. Listen through once for timing, and confirm the changed shots in a new clip.
