# Previous-learnings proof — Svalbard v4 frames (24 Dec 2026)

Updated after the Claude v29 fixes (item 12: proof PASS, update after
fixes). Written against the actual v4 frames in `frames/` (63 frames,
1920×1080; 48 byte-identical to v3, only shots 9/10/12/15/16/24 changed).
Previous videos' lessons continue, never reset; regressions fail. Claude
v29 passed items 1 (3/21/22 false land), 2 (hook clip), 5 (19 arrow),
6 (23 label), 7 (11 UAE plate), 9 (map count 21, or 20 collapsed),
10 (6/8 plates) — all untouched in v4.

| Learning | v4 frame evidence |
|---|---|
| First 10 s: pain points directly, then CTA; no splash | Hook clip unchanged (Claude PASS): shot 1 plate "NORWAY OWNS THESE ISLANDS" writes 0.25–1.45 s; shot 2 "YET RUSSIA RUNS A TOWN HERE"; shot 3 zone + "NO NAVAL BASE — AND THE SEAS ARE DISPUTED"; pain ends 9.819 s; pill writes 0:10, held to 0:13. Shot 24 end CTA pill again, over the Norwegian Sea. |
| All text written/animated on, nothing pops | Plates use reveal writing in start/mid/end states (shot-03-prepill → pill-write → end; shot-24 start → mid plates → end pill). Hook clip plates write over 0.8–1.4 s. |
| Arrows D single-outline reduced-glow lanes, drawn on | Shot 17 route, shot 19 cable lane Longyearbyen → Harstad (head south, Claude PASS item 5), shot 5 measuring line. Unchanged in v4. |
| Readable text, no collisions, no hidden subjects | Shot 24: whole zone + Svalbard with margin, mainland Norway/Kola labelled and visible, plates over open sea, southern zone uncovered. Shot 15: Pyramiden/Billefjorden labels clear, no white field. Shot 16: lakes dark with shorelines, no halos. Shots 9/10/12: whole-line treaty crops, no fragments above headings, no sliced line in 10 mid. |
| Sentence-by-sentence visual match | Each shot's end frame carries its sentence's subject (treaty articles 9/10/12 boxed text matches plates; 19 arrow direction matches "data goes south"; 24 thesis plates over the closing view of Svalbard + zone + mainland). |
| Real maps/images, verified licence/date/subject; no custom maps | Sentinel-2 mosaics, Kartverket official polygons, Natural Earth land, Rijksmuseum/Nasjonalbiblioteket historic maps, treaty facsimile, credited photos. Credits on frame incl. author + licence. See `image-licence-list-v8.md`. Shot 24 context land is disclosed vector land; satellite texture only inside the Kartverket land mask. |
| Honest distinct-view counting | `map-count-v4.md`: 21 distinct views (14 map + 7 photo/document), Kartverket family counted once; 20 if shot 24 is collapsed into that family. Either way ≥20, as Claude passed. |
| Credits never pushed off frame | Hook clip zoom is picture-only; plates/credits fixed. Shot 24 credit bottom-right clear of plates/pill. |
| Loudness −14 LUFS, peak ≤ −2 dBTP | Hook clip measured −14.2 LUFS, true peak −2.1 dBFS (ebur128), unchanged. |
| Gate basis stated honestly | No PASS claimed. Claude re-judgement, then ChatGPT thumbnail/retention/hooks, human listen, owner rendered-map yes, BY-SA decision all still owed. |

Known residuals (not hidden): shot 24 flat vector context land (only
Svalbard textured); shot 15 faint mosaic seam x≈610 and 3.5% pure-white
glacier detail at edges; shot 10 Article 2 excerpt ends at "…decree
suitable" because the following lines cannot be separated by a
whole-line crop.
