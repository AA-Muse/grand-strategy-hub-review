# Previous-learnings proof — Svalbard v5 frames (24 Dec 2026)

Updated after the Claude v30 fixes (his instruction: then update the
proof doc). Written against the actual v5 frames in `frames/` (63 frames,
1920×1080; 50 byte-identical to v4, only shots 10/15/19/23/24 changed).
Previous videos' lessons continue, never reset; regressions fail. Claude
v30 passed shot 16's sea mask, the 9 and 12 crops, and the map count
(21, or 20 collapsed) — all untouched in v5. He listened to nothing;
audio is NOT cleared and a human listen is owed.

| Learning | v5 frame evidence |
|---|---|
| First 10 s: pain points directly, then CTA; no splash | Hook clip unchanged (Claude PASS): shot 1 plate "NORWAY OWNS THESE ISLANDS" writes 0.25–1.45 s; shot 2 "YET RUSSIA RUNS A TOWN HERE"; shot 3 zone + "NO NAVAL BASE — AND THE SEAS ARE DISPUTED"; pain ends 9.819 s; pill writes 0:10, held to 0:13. Shot 24 end CTA pill again, lifted clear of the credit bar. |
| All text written/animated on, nothing pops | Plates use reveal writing in start/mid/end states (shot-03-prepill → pill-write → end; shot-24 start → mid plates → end pill). Hook clip plates write over 0.8–1.4 s. |
| Arrows D single-outline reduced-glow lanes, drawn on | Shot 17 route, shot 19 cable lane Longyearbyen → Harstad (head south, previously passed; base land restored under it in v5, lane itself unchanged), shot 5 measuring line. |
| Readable text, no collisions, no hidden subjects | Shot 24: "SVALBARD" south of the archipelago, clear of leader and zone dash; pill bottom 1024 vs credit bar top 1036. Shot 10 mid ends after "territorial waters.", highlight box clear of the last line. Shots 9/12 crops untouched (passed). Shot 15: Pyramiden/Billefjorden labels clear, no navy blobs, no seam. Shot 23: label tied to dot, no navy patches. Shot 19: mainland present under the Harstad end. |
| Sentence-by-sentence visual match | Each shot's end frame carries its sentence's subject (treaty articles 9/10/12 boxed text matches plates; 19 arrow direction matches "data goes south" and now lands on visible mainland; 24 thesis plates over the closing view of Svalbard + zone + mainland). |
| Real maps/images, verified licence/date/subject; no custom maps | Sentinel-2 mosaics (15/23 feather re-mosaics of the exact recorded scenes, same years/credit), Kartverket official polygons, Natural Earth land, Rijksmuseum/Nasjonalbiblioteket historic maps, treaty facsimile, credited photos. Credits on frame incl. author + licence; shot 19 credit now includes the land credit. See `image-licence-list-v9.md`. Context land on 19/24 is disclosed vector land; satellite texture only inside the land mask. |
| No painted-over land (new v5 lesson) | Sea fill only outside the real coastline on every Sentinel scene (16 method). Checked all six: 1 clean (116 gradient-navy px on land interior), 15 82,859→170, 16 passed/untouched, 19 missing mainland found and restored (275,284→9,759), 23 67,197→85, 24 texture inside mask only. |
| Honest distinct-view counting | `map-count-v5.md`: 21 distinct views (14 map + 7 photo/document), Kartverket family counted once; 20 if shot 24 is collapsed into that family. Either way ≥20, as Claude passed. |
| Credits never pushed off frame | Hook clip zoom is picture-only; plates/credits fixed. Shot 24 credit bottom-right clear of plates and the lifted pill. |
| Loudness −14 LUFS, peak ≤ −2 dBTP | Hook clip measured −14.2 LUFS, true peak −2.1 dBFS (ebur128), unchanged. Full-video audio not built/cleared. |
| Gate basis stated honestly | No PASS claimed. Claude re-judgement, then ChatGPT thumbnail/retention/hooks, human listen, owner rendered-map yes, BY-SA decision (2/11/14) all still owed. |

Known residuals (not hidden): shot 19/24 flat vector context land where
satellite texture is absent (19's mainland feather transition faintly
visible); shot 15/23 overlap zones are feather blends of the same
recorded scenes across dates; shot 15 pure-white glacier detail 3.7% of
the crop.
