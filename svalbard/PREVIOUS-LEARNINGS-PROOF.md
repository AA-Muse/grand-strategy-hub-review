# Previous-learnings proof — Svalbard v6 frames (24 Dec 2026)

Updated after the Claude v5 fixes (his instruction: then update the
proof doc). Written against the actual v6 frames in `frames/` (63
frames, 1920×1080; 54 byte-identical to v5 by SHA-256, only shots
15/19/24 changed). Previous videos' lessons continue, never reset;
regressions fail. Claude v5 passed the 24 pill, 23, 10 mid, 16, 9, 12,
the map count (21, or 20 collapsed) and the hook clip — all untouched
in v6. He listened to nothing; audio is NOT cleared and a human
listen is owed.

| Learning | v6 frame evidence |
|---|---|
| First 10 s: pain points directly, then CTA; no splash | Hook clip byte-identical (Claude PASS): shot 1 plate "NORWAY OWNS THESE ISLANDS" writes 0.25–1.45 s; shot 2 "YET RUSSIA RUNS A TOWN HERE"; shot 3 zone + "NO NAVAL BASE — AND THE SEAS ARE DISPUTED"; pain ends 9.819 s; pill writes 0:10, held to 0:13. Shot 24 end CTA pill again, unchanged (PASS), stray leader above the label now deleted. |
| All text written/animated on, nothing pops | Plates use reveal writing in start/mid/end states (shot-03-prepill → pill-write → end; shot-24 start → mid plates → end pill). Hook clip plates write over 0.8–1.4 s. Shot 19 plates reflowed, same words/sizes, still written-on plates. |
| Arrows D single-outline reduced-glow lanes, drawn on | Shot 17 route, shot 19 cable lane Longyearbyen → Harstad (head south, unchanged; now fully visible — plates moved left of it, both ringed ends clear of frame top and credit bar), shot 5 measuring line. |
| Readable text, no collisions, no hidden subjects | Shot 24: "SVALBARD" clear of zone dash, stray leader deleted, pill bottom 1024 vs credit bar top 1036. Shot 19: leader ends above its label (label bbox y89–140), plates left of the lane (right edges x733/x648 vs lane x≈985–1007), Harstad ring bottom y1021 vs credit top y1036. Shot 15: Pyramiden/Billefjorden labels clear, uniform navy water, no straight seam at 200% (x≈590/x≈900 crops read by builder). Shots 9/10/12 crops untouched (passed). |
| Sentence-by-sentence visual match | Each shot's end frame carries its sentence's subject (treaty articles 9/10/12 boxed text matches plates; 15 Pyramiden dot/plate over the fjord view, west framing kept; 19 arrow direction matches "data goes south", lands on visible mainland, lower cable no longer hidden by the plate; 24 thesis plates over the closing view). |
| Real maps/images, verified licence/date/subject; no custom maps | Sentinel-2 mosaics (15 colour-matched re-mosaic of the exact recorded scenes, same years/credit; 19 same texture reprojected to centre 73.27°N), Kartverket official polygons, Natural Earth land, Rijksmuseum/Nasjonalbiblioteket historic maps, treaty facsimile, credited photos. Credits on frame incl. author + licence. No new sources or licences in v6; the Pyramiden photo option was not used (map count would fall to 20/19). See `image-licence-list-v10.md`. |
| No painted-over land, no mosaic straight edges (v5/v6 lessons) | Sea fill never lands on isolated land: shot 15 uniform water is outside-coastline + sea-connected colour water only, inland lakes/glaciers untouched, isolated navy-on-land 50 px (largest 19 px). Blend ratio ramps across the whole scene overlap (smoothstep), scenes colour-matched to midpoint before blending — no saturated-alpha straight edges. |
| Honest distinct-view counting | `map-count-v6.md`: 21 distinct views (14 map + 7 photo/document), Kartverket family counted once; 20 if shot 24 is collapsed. v6 changes no shot's subject/source family (15 same view, 19 same view reframed 0.28° of latitude, 24 leader deleted). |
| Credits never pushed off frame | Hook clip zoom is picture-only; plates/credits fixed. Shot 19 credit bar no longer cuts the Harstad ring; shot 24 credit clear of plates and pill. |
| Loudness −14 LUFS, peak ≤ −2 dBTP | Hook clip measured −14.2 LUFS, true peak −2.1 dBFS (ebur128), byte-identical. Full-video audio not built/cleared. |
| Gate basis stated honestly | No PASS claimed. Claude re-judgement, then ChatGPT thumbnail/retention/hooks, human listen, owner rendered-map yes, BY-SA decision (2/11/14) all still owed. |

Known residuals (not hidden): shot 15 overlap zone is a
colour-matched blend of the same two recorded scenes across dates,
shore sediment fringe remains land-coloured along the coast; shot
19/24 flat vector context land where satellite texture is absent;
shot 15 pure-white glacier detail as in v5 (west framing kept).
