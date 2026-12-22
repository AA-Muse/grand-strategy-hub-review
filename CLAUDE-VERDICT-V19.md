# Claude verdict — Cuba v19 (exact text, saved whole 22 Dec 2026)
Source chat https://claude.ai/chat/8882fba6-e2ec-3a0e-938c-ef4915b043b1, sent fresh 22 Dec 2026 after history check (no v19 verdict/send existed; 11:18 PKT attempt had not landed), reply finished 12:28 PM PKT 22 Dec 2026. Commit ad869ebe65fc1b9a29adb00544d370109bf7aea4. No limit/reset notice shown after.

---

Checking the rendered frames and diffs.

I’ll pull that commit, check the files and the five changed shots, and compare the new clip with v18 before giving the verdict.

Read 9 files, ran 6 commands, updated memory

CUBA v19: CLAUDE VERDICT (22 Dec 2026)

Overall: FIX. Do not send to the owner. 25 PASS, 5 FIX (12, 20, 21, 22, 23). 15 and 17 are now fixed.

Commit: ad869ebe65fc1b9a29adb00544d370109bf7aea4

Seen: both clean sheets, full frames 12, 15, 17, 20 and 23, and cuba-review-v19.mp4 through sampled frames and a frame-by-frame numerical comparison with v18. Only the five stated frames changed, plus 13 animation states. I did not open the states themselves or see the 1080p master.

Not heard: I did not listen. The audio stream is identical to v18, at -14.2 LUFS.

Changed and affected shots
Shot	Verdict	What I saw
12	FIX (small)	Havana dot, open-sea route and whole island are right. The “treasure route home” label now covers the lower half of the arrowhead
15	PASS	“28 km land border (line approximate)” is on screen
17	PASS	Arrow comes from open water to Playa Giron on the eastern shore; caption is whole
20	FIX	The western hills show, but the whole western end is shaded as high ground, flat land included
23	FIX	Same fault. The southern plain and western tip are tan, and “WESTERN HILLS” sits on the plain
21, 22	FIX (video only)	Stills are fine, but the video is upscaled from the 960x540 review clip, so the 1080p master is softer for both shots

The other 23 shots keep their PASS. I found no new fault in them.

Exact fixes
12: move “treasure route home” below the line, clear of the arrowhead and dashes.
20 and 23: shade by real elevation, not a western window. Keep the Guaniguanico range (Organos and Rosario) raised, and the southern plain and western tip pale. Put “WESTERN HILLS” on the range.
21 and 22: use native 1080p. If the build can’t recreate them, cut those segments from the v18 1080p master, not the review clip.
Previous learnings
Lesson	Result
Frame 1 map, headlines, CTA and timing	Carried; timing still needs a human listen
Arrows D and water routes	17 fixed; FAIL: 12 arrowhead
Geography exact	12 dot fixed; FAIL: 20, 23 shading
Sentence VO match	15 fixed; 20 caption “pale = flat” is still untrue in the west
No regressions	FAIL: 12 arrowhead, 21/22 video quality
Verified claims only	The proof’s 20 “caption now matches shading” line does not hold
22 distinct views, title and tags	Carried as stated, not recounted
Still open
A human listen-through of the whole clip, especially the shot 19 splice. Audio is not cleared.
A named source for shot 25.
S5/S6/S7 primaries and freeze recheck.
Castro LOC rights and resolution.
JFK missile-map retrieval.
B8/B9 freeze recheck.
Resubmit

Send frames 12, 20 and 23, and a new clip cut from the new master. State in the manifest where the 21/22 video came from. Leave everything else untouched.
