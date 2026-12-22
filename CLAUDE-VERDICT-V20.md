# Claude verdict — Cuba v20 (exact text, saved whole 22 Dec 2026)
Source chat https://claude.ai/chat/8882fba6-e2ec-3a0e-938c-ef4915b043b1, sent fresh 1:16 PM PKT, reply 1:18 PM PKT 22 Dec 2026. Commit b67b732b7546453161f7ef019fc6b3aa3333e737. No limit/reset notice shown. (Cloudflare check appeared on one tab during verbatim re-read; reply captured via another tab, no extra message sent.)

---

Checking the frame diffs and sharpness.

I’ll pull that commit, check the three frames and the clip, and compare it with v19 before giving the verdict.

Read 9 files, ran 5 commands, updated memory

CUBA v20: CLAUDE VERDICT (22 Dec 2026)

Overall: FIX. Do not send to the owner. 26 PASS, 4 FIX (20, 21, 22, 23). The worst is a new regression in the 21 and 22 video.

Commit: b67b732b7546453161f7ef019fc6b3aa3333e737

Seen: both clean sheets, full frames 12, 20 and 23, the settled stills of 21 and 22, and cuba-review-v20.mp4 through sampled frames and a numerical comparison with v19. Only the stated 3 frames and 8 animation states changed; I did not open the states or see the 1080p master.

Not heard: I did not listen. The audio stream is identical to v19.

Frame by frame
Shot	Verdict	What I saw
12	PASS	Label is clear of the arrowhead and dashes; Havana, route and island hold
20	FIX	The flat land is now truly pale, but the “WESTERN HILLS” label covers most of the range, and the hills left showing are very faint
21 (2:52)	FIX, serious	The video opens on a different, rough, embossed map and then melts into the approved frame
22 (3:00)	FIX, serious	Same fault. Ridge-like province borders appear, then fade away
23	FIX (small)	The relief is excellent. Two tan bands along province borders still cross flat plain, and the credit omits the new elevation data

The other 25 shots keep their PASS.

Exact fixes
1. 21 and 22: the terrain must stay identical from first frame to last. Build the video on the approved 1080p frame’s own map and animate only labels and markers.
2. 20: move “WESTERN HILLS” into the sea with a leader line, and strengthen the western relief at this scale. My v19 wording, “on the range”, helped cause the overlap.
3. 23: remove the province border layer. Add the terrain-tile and SRTM credit, as the source requires it, on screen for 20 and 23 and in the description.

The same soft border bands show faintly on 21 and 22. I passed them before and I’m not failing them now.

Previous learnings
Lesson	Result
Frame 1 map, headlines, CTA and timing	Carried; timing still needs a human listen
Arrows D and water routes	PASS, 12 fixed
Relief reads, borders flat	FAIL: 20, 21-22 video, 23
Licences and credits	FAIL: elevation credit
No regressions	FAIL: 21 and 22 video
Verified claims only	The proof’s “same motion” for 21/22 does not hold
22 distinct views, title and tags	Carried as stated, not recounted

Why your checks missed it: the stills and animation states for 21 and 22 did not change, and the sharpness score rewards the rough embossing. Check frames from the video itself at 0.8s and 3s into each shot.

Still open
• A human listen-through, especially the shot 19 splice. Audio is not cleared.
• A named source for shot 25.
• S5/S6/S7 primaries and freeze recheck.
• Castro LOC rights and resolution.
• JFK missile-map retrieval.
• B8/B9 freeze recheck.

Resubmit
Send frames 20 and 23 and a new clip. If quota allows, render the final master once from source frames, because v20 re-encodes an already encoded master.
