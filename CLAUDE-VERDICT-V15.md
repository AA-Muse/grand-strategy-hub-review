# Claude verdict — Cuba v15 (exact text, saved whole 22 Dec 2026)
Source chat: https://claude.ai/chat/d19abc79-89b6-3aab-b20b-232a6dd9d7e3 ("Cuba v15 Claude re-review"), Claude response timestamp shown 3:16 AM, 22 Dec 2026. Preamble: “I’ll check your Cuba notes, then open the pinned commit and confirm both contact sheets are viewable before giving any verdict.”

Claude verdict: Cuba v15, commit 046ec029f87443218604cdadd1bb01f234fb3bb2 (22 Dec 2026)
Overall: FIX

Not approved, and nothing goes to the owner. 22 of 30 stills need fixes and 8 pass as stills. The geography claims for 01, 04, 08 and 28 are not true in the images.

What I saw

I can see contact-sheet-clean-1-v15.jpg (01–14, including 07a) and contact-sheet-clean-2-v15.jpg (15–28, including 25a) at this commit. Each tile is 640×360, and I enlarged tiles to check them.

I also read the learnings proof, metadata-v15.md, MANIFEST-v14.md and CLAUDE-VERDICT-V13.md. I have not seen v15 full frames, animation states, a clip or audio. No web search.

Most serious errors
01: FLORIDA STRAITS is by Mexico’s Yucatán. KEY WEST is at the eastern end, near Key Largo/Miami.
04: FLORIDA is on Andros, in the Bahamas. The real Florida tip is hidden behind the headline.
28: FLORIDA is east of the peninsula, over the Bahamas.
08: FLORIDA KEYS is well east of the Keys, towards the Bahamas.
10: HAITI is still on the Dominican Republic.
Frame by frame
Frame	Verdict	Exact fix or note
01	FIX	Move FLORIDA STRAITS between Florida and Cuba, and KEY WEST to the western end of the Keys. Lengthen the arrow stub. Keep the scale bar off Cuba.
02	FIX	OCCUPIED is on Mexico, INVADED BY PROXY covers Jamaica, and EMBARGO crowds Hispaniola. Move all chips into clear water and separate the two top plates.
03	PASS	Headline, markers and attribution are clear.
04	FIX	Reframe so Florida shows below the headline, label it, and draw a full Florida-to-Cuba arrow. The bar proportions and “along the island” wording pass.
05	PASS	The line follows the island with end ticks.
06	FIX	“31 km” is still detached. Put it beside the measure.
07	FIX	The line still strikes through “~760 km”. Offset the label.
07a	FIX	The headline says three lanes, but none is drawn. Show all three, clear of the headline.
08	FIX	Move FLORIDA KEYS onto the Keys and seat FLORIDA on land. Replace the thin stick with a D tapered lane.
09	FIX	The path is in the channel, but it is still a thin stick. Use a D lane.
10	FIX	Move HAITI west onto Haiti. Run a D lane right through the passage, not a stub beside Cuba’s tip.
11	FIX	Use three D lanes, larger labels, and each label beside its lane.
12	FIX	SPAIN’S TREASURE ROUTES shows no route, and the old map cuts off western Cuba. Show both.
13	PASS	Text and credit are clear.
14	PASS	Text and source are clear.
15	FIX	The image is too dark to read the bay on a phone. Brighten it and outline the base.
16	PASS	Both dots are now on the coast in plausible places. The v14 error is fixed.
17	FIX	The arrow cuts through the caption (“collapsed in”). Reroute it.
18	PASS	Castro is named and credited. “After Castro took power” reads as a fragment, and rights stay open.
19	FIX	The orange shape spills into the sea. From my own knowledge, missile sites were also in central Cuba (Sagua la Grande, Remedios). Source the area and correct the “western Cuba” caption.
20	FIX	“Mostly plain” looks like any base map. Shade the lowland against the three ranges.
21	FIX	Relief is still unreadable. Add hillshade or an oblique terrain view.
22	FIX	Same: the mountains do not read.
23	FIX	Same: the hills do not read.
24	FIX	CUBA is still in the Caribbean; put it on the island. The Windward Passage looks the shorter way to Havana, so source the western route or redraw it.
25a	FIX	Same label and route fixes as 24.
25	FIX	MEXICO is still in Gulf water, and the arrow starts at sea. Label the land and start at a sourced port. Add the suspension source.
26	PASS	The marker is now on Havana Bay. Separate the two touching bottom plates.
27	PASS	Both sides are attributed. I did not verify the quotes.
28	FIX	Seat FLORIDA on the peninsula and draw a full arrow. The claimed subscribe tail is not visible in this still.
v14 items
Fixed: burned-in tags, the 16 dots, the 1,250 km wording, arrows crossing Cuba in 24/25a, the 26 dot, and 28 is now visible.
Partly fixed: 19 now has an area, but it is wrong as drawn.
Missed: 02 chips; 04 label and arrow; 06; 07; 07a lanes; 08–11 lanes; 11 labels; 10 arrow and HAITI; 12 routes; 21–23 relief; 24/25a CUBA label; 25 MEXICO.
Unverified: loudness.
Previous-learnings checklist
Lesson	Status
Story from frame 1, pain by 30s, answer by 60s	OPEN: timing not visible
CTA after answer and at end	OPEN: 07a card seen; timing and end tail not seen
ChatGPT headlines kept	PASS (03, 07a, 12)
Text written on, nothing pops	OPEN: no states or clip
Arrows D, reduced glow, water routes	FAIL
Every scene animated, smooth transitions	OPEN
Real maps and licences	OPEN: map-plan-v15 absent
At least 20 distinct views	OPEN: I count about 22 including documents and photo, not 24; eight shots share one Cuba base
Sentence-to-visual match	FAIL (07a, 12)
Leader named	PASS; rights open
True scale and end ticks	PASS on visual check of 04–07
Clean labels, no internal tags	PASS for tags
Captions whole, nothing struck through	FAIL (07, 17)
Geography exact	FAIL
Neutrality, fuel share and bpd apart	PASS on these stills
Exact verdicts saved whole	FAIL: v14 verdict not in repo
Claude can see the material	PARTIAL: sheets only
Music, -14.2 LUFS	OPEN: -14.17 LUFS is reported before mux; no audio
Title 80–100 characters	PASS: 87
SEO and thumbnail	PASS for tags (485 characters, no duplicates); cards unverified; thumbnail not re-reviewed
No regressions, never worse	FAIL: known faults carried over, and 06/07 had passed in v12
Resubmit list
Fix the geography labels in 01, 04, 08, 10, 24, 25a, 25 and 28. Check each against coastlines, not only against overlap.
Fix all the other FIX rows.
Upload all 30 full frames at 1920×1080, start/mid/end states and the v15 clip with final audio.
Add MANIFEST-v15, map-plan-v15, the script, CLAUDE-SEND-V15 and an updated README (it still describes v13).
Save this verdict whole as CLAUDE-VERDICT-V15.md, and add the v14 text if you have it.
Still open: licence gates, primary sources, shot 18 rights, shot 19 source map, distinct-view count and final loudness.
