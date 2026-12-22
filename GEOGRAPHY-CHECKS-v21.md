# Geography checks v21 — automated, NE 10m land point-in-polygon
Label plate CENTRE anchored at lon/lat through that frame's projection (anchor mm).

| Shot | Label | lon,lat | Expected | Actual | OK |
|---|---|---|---|---|---|
| 01 | FLORIDA | -81.45,26.12 | land | land | YES |
| 01 | FLORIDA STRAITS | -80.40,23.95 | water | water | YES |
| 01 | CUBA | -79.60,22.02 | land | land | YES |
| 02 | UNITED STATES | -82.50,30.20 | land | land | YES |
| 02 | CUBA | -83.80,22.35 | land | land | YES |
| 02 | OCCUPIED | -82.00,14.70 | water | water | YES |
| 02 | LEASED | -73.50,14.70 | water | water | YES |
| 02 | INVADED BY PROXY | -82.00,12.85 | water | water | YES |
| 02 | EMBARGO | -73.50,12.85 | water | water | YES |
| 03 | CUBA | -79.60,22.02 | land | land | YES |
| 04 | FLORIDA | -81.45,25.95 | land | land | YES |
| 04 | CUBA | -79.60,22.02 | land | land | YES |
| 05 | CUBA | -79.60,22.02 | land | land | YES |
| 06 | CUBA | -83.60,22.30 | land | land | YES |
| 07 | ~760 km | -79.10,22.70 | water | water | YES |
| 07a | FLORIDA STRAITS | -83.40,23.45 | water | water | YES |
| 07a | YUCATAN CHANNEL | -84.55,20.15 | water | water | YES |
| 07a | WINDWARD PASSAGE | -74.35,18.95 | water | water | YES |
| 08 | FLORIDA | -81.45,25.95 | land | land | YES |
| 08 | FLORIDA KEYS | -81.78,24.55 | land | land | YES |
| 08 | CUBA | -79.60,22.02 | land | land | YES |
| 09 | MEXICO | -89.30,20.30 | land | land | YES |
| 09 | CUBA | -83.80,22.35 | land | land | YES |
| 10 | CUBA | -77.50,21.30 | land | land | YES |
| 10 | HAITI | -72.35,18.95 | land | land | YES |
| 11 | CUBA | -79.60,22.02 | land | land | YES |
| 11 | FLORIDA STRAITS | -84.10,25.30 | water | water | YES |
| 11 | YUCATAN CHANNEL | -84.90,19.05 | water | water | YES |
| 11 | WINDWARD PASSAGE | -70.30,21.15 | water | water | YES |
| 20 | LOWLAND PLAIN | -77.60,21.55 | land | land | YES |
| 20 | WESTERN HILLS | -83.95,23.55 | water | water | YES |
| 20 | ESCAMBRAY | -80.05,21.92 | land | land | YES |
| 20 | SIERRA MAESTRA | -76.75,20.30 | land | land | YES |
| 21 | SIERRA MAESTRA | -75.90,20.28 | land | land | YES |
| 22 | ESCAMBRAY MOUNTAINS | -79.72,21.82 | land | land | YES |
| 23 | WESTERN HILLS | -82.98,22.83 | land | land | YES |
| 24 | CUBA | -78.30,21.15 | land | land | YES |
| 24 | VENEZUELA | -68.60,10.35 | land | land | YES |
| 25a | CUBA | -78.30,21.15 | land | land | YES |
| 25a | VENEZUELA | -68.60,10.35 | land | land | YES |
| 25 | MEXICO | -98.10,21.50 | land | land | YES |
| 25 | CUBA | -78.30,21.15 | land | land | YES |
| 27 | CUBA | -79.60,22.02 | land | land | YES |
| 28 | FLORIDA | -81.45,25.95 | land | land | YES |
| 28 | CUBA | -79.60,22.02 | land | land | YES |

## Sea-lane water checks (smoothed lane path sampled, inverse-projected)
| Shot | From | To | Samples | Land samples |
|---|---|---|---|---|
| 01 | (-81.86, 24.4) | (-82.48, 23.52) | 36 | none |
| 04 | (-81.86, 24.4) | (-82.48, 23.52) | 36 | none |
| 07a | (-85.6, 24.25) | (-79.7, 25.18) | 36 | none |
| 07a | (-86.0, 23.6) | (-86.05, 20.1) | 36 | none |
| 07a | (-74.55, 21.15) | (-73.88, 19.65) | 36 | none |
| 08 | (-85.9, 24.3) | (-79.8, 26.85) | 36 | none |
| 09 | (-86.0, 24.3) | (-86.25, 18.7) | 35 | none |
| 10 | (-74.65, 21.35) | (-73.8, 19.15) | 35 | none |
| 11 | (-85.6, 24.25) | (-79.8, 26.85) | 36 | none |
| 11 | (-86.0, 23.4) | (-86.05, 20.2) | 36 | none |
| 11 | (-74.6, 21.25) | (-73.92, 19.85) | 36 | none |
| 24 | (-67.6, 11.75) | (-82.62, 23.72) | 35 | none |
| 25a | (-67.6, 11.75) | (-82.62, 23.72) | 35 | none |
| 25 | (-95.8, 19.52) | (-82.62, 23.72) | 36 | none |
| 28 | (-81.86, 24.4) | (-82.48, 23.52) | 36 | none |

## Florida Straits deep-water route checks (Claude v17 waypoints)
Route must turn north between Florida and the Bahamas roughly through
24.0N 81.0W, 24.5N 80.1W, 25.7N 79.7W, 27.0N 79.8W; no sample east of
79.30W (Great Bahama Bank); northbound samples in channel band 80.45-79.35W.
| Shot | Bank samples (lon>-79.30) | Channel-band violations | Nearest approach to in-extent waypoints (deg) |
|---|---|---|---|
| 07a | none | none | [((-81.0, 24.0), 0.0), ((-80.1, 24.5), 0.0)] |
| 08 | none | none | [((-81.0, 24.0), 0.0), ((-80.1, 24.5), 0.0), ((-79.7, 25.7), 0.0), ((-79.8, 27.0), 0.15)] |
| 11 | none | none | [((-81.0, 24.0), 0.0), ((-80.1, 24.5), 0.0), ((-79.7, 25.7), 0.0), ((-79.8, 27.0), 0.15)] |


Photo/historic shots (12,13,14,15,17,18,26): no lon/lat projection; verified visually full-size.
Shot 12: unchanged from v20 (PASS). Shot 15/17: unchanged (PASS).

## Shot 20 (v21, Claude v20 FIX)
"WESTERN HILLS" plate centre now in the sea at -83.95,23.55 (water, table
above), clear of the range; leader line from the plate to Sierra de los
Organos at -83.80,22.60 (DEM 306 m), ring marker on the range. Relief
strengthened at island scale by a stronger island-wide DEM rule (no
geographic window): blend factor 0 at DEM <=40 m rising to 0.95 at >=210 m
(v20: 0 at <=80 m to 0.88 at >=350 m), darker hypsometric stops
(40 m (176,150,92), 120 m (162,120,70), 250 m (148,102,58), 450 m
(142,94,54), 800 m (172,130,84), 1400 m (214,186,142), 2000 m
(240,228,200)), DEM hillshade gain 0.012 -> 0.020. Same DEM as v20 (AWS
Terrain Tiles terrarium z10, SRTM-derived; tiles x270-301 y443-455
refetched, sample elevations identical to v20: Organos 306 m, Rosario
647 m, southern plain 27 m, Pico Turquino 1,933 m).
Sampled evidence (DEM metres; frame RGB 7x7 mean at that lon/lat):
| Place | lon,lat | DEM | v20 frame20 | v21 frame20 | v20 frame23 | v21 frame23 |
|---|---|---|---|---|---|---|
| Organos ridge | -83.80,22.60 | 306 | under label plate | leader ring (yellow) on dark-brown range | (156,130,79) tan | (224,163,98) sunlit tan |
| Rosario ridge | -83.16,22.73 | 647 | (155,135,63) tan | (234,190,114) bright tan, range reads clearly | (205,149,92) tan | (190,130,76) tan/brown |
| Southern plain | -83.60,22.35 | 27 | (171,202,142) pale | (172,203,143) pale, unchanged | (139,173,113) pale | (140,174,113) pale |
| Southern plain E | -83.25,22.42 | 10 | (171,202,142) pale | (171,202,142) pale, unchanged | (139,173,113) pale | (139,173,112) pale |
| Guanahacabibes (western tip) | -84.40,21.95 | 11 | (182,218,151) pale | (182,218,151) pale, unchanged | (139,172,118) pale | (140,173,117) pale |
| Havana lowland | -82.37,23.11 | 17 | (182,215,148) pale | (181,213,148) pale | (142,178,114) pale | (139,173,112) pale |
Caption "Pale = flat or rolling plain" stays true: plain/tip samples are
unchanged pale (below the 40 m threshold), ranges now sample strong
tan/brown. Escambray/Sierra Maestra deepen by the same island-wide rule.

## Shot 23 (v21, Claude v20 FIX)
Province border layer removed entirely: land is shaded from the DEM only
(hypsometric ramp + NW hillshade, relief_dem_only in build/build_v21.py);
the CC0 physical-map proxy layer that carried the province borders is not
used on this shot at all, so no border bands can appear. Ramp stops keep
the v20 look (plain ~ (140,174,113), hills tan/brown; samples above).
Border-band evidence: in the plain region (x400-1650, y300-760, plates
excluded) 1,280 px were much tanner in v20 than v21 (R-G difference >25),
concentrated in a vertical band x~1210-1230, y~360-630 — the province
border band crossing flat plain; in v21 that band samples plain green
(e.g. (1225,600): v20 (121,137,89) olive-tan -> v21 (128,151,103) green;
plain samples in the table unchanged). Full-size visual check: no tan
bands cross the southern plain in v21; relief on Organos/Rosario retained.
Note (Claude v20): soft border bands faintly on 21/22 stills were passed
before and not failed; 21/22 frames/states are byte-identical to v20.

## Elevation credit (shots 20 and 23, on screen + description)
On screen (both shots, two plates, bottom-right):
"Elevation: Terrain Tiles (Tilezen/Mapzen, AWS Open Data)" /
"SRTM terrain data courtesy of the U.S. Geological Survey".
Source of required wording, verified 22 Dec 2026: the AWS Registry of Open
Data "Terrain Tiles" page (registry.opendata.aws/terrain-tiles) gives its
License as the Tilezen joerd attribution document
(github.com/tilezen/joerd/blob/master/docs/attribution.md). That document's
"Required attribution" list includes, verbatim:
"* Global ETOPO1 terrain data U.S. National Oceanic and Atmospheric
Administration" and "* United States 3DEP (formerly NED) and global
GMTED2010 and SRTM terrain data courtesy of the U.S. Geological Survey."
The other lines in that list are regional sources (ArcticDEM, Australia,
Austria, Canada, Europe, Mexico, New Zealand, Norway, United Kingdom) that
do not cover Cuba. The full required-attribution block is reproduced in
the description text in metadata-v21.md. On screen the credit names the
terrain tiles and carries the SRTM courtesy line; no licence claim beyond
the source wording is made.

## Shots 21/22 video (v21, Claude v20 FIX)
Package frames/states byte-identical to v20. Video rebuilt on the PASS
1920x1080 frame's own map: plate/marker rectangles inpainted from the PASS
frame's surrounding pixels (Laplace diffusion), exact plates/marker write
on over that terrain; no regenerated base, no melt/crossfade into the PASS
frame, native 1920x1080. Pre-encode state diffs vs PASS frame outside
plate/marker rectangles: mean abs diff 0.0, max 0, 0% px >10 (states
0/4/8, both shots) — terrain outside the labels is the PASS frame itself.
Video-frame checks (frames extracted from the encoded master at 0.8s and
3s into each shot, diffed vs PASS frame outside plate/marker rectangles,
slow-push compensated) are reported in MANIFEST-v21.md.
Measure lines 05/06/07 cross land by design (island measures, end ticks, no arrowheads).
