# Geography checks v23 — automated, NE 10m land point-in-polygon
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
Shot 12: unchanged from v20 (PASS). Shot 15/17: unchanged (PASS). All label/lane checks above re-run in the v23 build pass: 45/45 labels OK, 15/15 lanes water-only, straits checks clean.

## Shot 20 (v23, DEM ONLY land + sea lines removed)
Land shaded from the DEM only: AWS Terrain Tiles terrarium z10
(SRTM-derived, tiles x270-301 y443-455 refetched 22 Dec 2026 and
validated; sample elevations identical to v21/v22: Organos 306 m,
Rosario 647 m, southern plain 27 m, Pico Turquino 1,933 m). The CC0
physical-map proxy layer is not used at all on this shot (v22, same
method as shot 23) — no province-border layer exists in the DEM, so no
border bands can appear on the plain. Pale lowland ramp + NW hillshade
damped to nil below 40 m / full above 150 m, unchanged from v22.
Sea lines removed (v23, Claude earlier-commit v21 shot-20 item): in v22
dark broken arcs still showed in the sea (north of central Cuba,
south-west of eastern Cuba, east edge) — warped CC0 relief spill in the
base map outside the NE coastline, outside land_mask, so DEM-only land
could not remove them. V23 flattens the sea to the base map's own clean
navy gradient + faint graticule (per-row sea colour sampled from the
base at x=20, open sea every row; vertical graticule redrawn 1px at the
base graticule longitudes with the base graticule delta), pastes the
same DEM land (incl. NE neighbour islands: Bahamas, Isla de la
Juventud, cays) under the same land_mask, and redraws the coastline
outline. Shared Map class untouched; no other shot changed.
Labels/leader/scale bar/credit unchanged from v21/v22: WESTERN HILLS
plate centre in the sea at -83.95,23.55, leader to Sierra de los
Organos -83.80,22.60 (DEM 306 m).
Sampled evidence, sea where the arcs were (frame px; lon,lat; RGB 7x7
mean; v23 value = clean sea row colour at that y):
| Place | px | lon,lat | v22 frame20 | v23 frame20 |
|---|---|---|---|---|
| Arc N of central Cuba | 1168,389 | -78.18,22.64 | (4,36,79) dark arc | (0,35,87) clean sea |
| Arc SW of eastern Cuba | 1020,815 | -79.12,20.13 | (2,31,79) dark arc | (0,48,107) clean sea |
| Arc east edge | 1795,690 | -74.19,20.86 | (3,38,87) dark arc | (0,45,102) clean sea |
| Arc south-east | 1840,874 | -73.91,19.78 | (1,30,77) dark arc | (0,51,109) clean sea |
Sampled evidence, land (DEM metres; frame RGB 7x7 mean at that lon/lat;
v22 and v23 measured identical at every land sample):
| Place | lon,lat | DEM | v22 frame20 | v23 frame20 |
|---|---|---|---|---|
| Rosario ridge | -83.16,22.73 | 647 | (216,161,97) tan | (216,161,97) tan |
| Sierra Maestra (Turquino) | -76.835,19.989 | 1933 | (196,184,144) pale peak | (197,184,145) pale peak |
| Southern plain | -83.60,22.35 | 27 | (170,201,141) pale | (170,201,141) pale |
| Southern plain E | -83.25,22.42 | 10 | (169,200,140) pale | (169,200,140) pale |
| Guanahacabibes (western tip) | -84.40,21.95 | 11 | (169,200,140) pale | (169,200,140) pale |
| Havana lowland | -82.37,23.11 | 17 | (170,202,142) pale | (170,202,142) pale |
| Central plain W | -79.30,21.75 | 28 | (171,201,143) pale | (171,201,143) pale |
| Eastern plain | -77.90,21.10 | 62 | (170,200,138) pale | (170,200,138) pale |
Caption "Pale = flat or rolling plain" stays true: every plain/tip
sample is pale in v23, ranges sample tan/brown. Full-size visual check
(frame 20, 1920x1080): no dark broken sea lines anywhere in the sea, no
province-border bands on the island, plain pale/flat, western hills /
Escambray / Sierra Maestra read as shaded ranges, WESTERN HILLS sea
label + leader to the range, terrain-tile/SRTM credit on screen,
neighbour islands (Bahamas etc.) preserved with coastline outline.
Shot 23 unchanged from v21 (DEM-only, byte-identical frame/states).
Note: soft border bands faintly on 21/22 stills were passed before and
not failed; 21/22 frames/states byte-identical to v21/v22, video
PASS-frame method kept (clip-frames/ 21/22 at 0.8s and 3s from the
encoded master).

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
the description text in metadata-v23.md. On screen the credit names the
terrain tiles and carries the SRTM courtesy line; no licence claim beyond
the source wording is made.

## Shots 21/22 video (unchanged in v23, Claude v20 FIX method)
Package frames/states byte-identical to v20. Video rebuilt on the PASS
1920x1080 frame's own map: plate/marker rectangles inpainted from the PASS
frame's surrounding pixels (Laplace diffusion), exact plates/marker write
on over that terrain; no regenerated base, no melt/crossfade into the PASS
frame, native 1920x1080. Pre-encode state diffs vs PASS frame outside
plate/marker rectangles: mean abs diff 0.0, max 0, 0% px >10 (states
0/4/8, both shots) — terrain outside the labels is the PASS frame itself.
Video-frame checks: clip-frames/14,20,21,22 at 0.8s and 3s into each
shot extracted from the encoded v23 master (MANIFEST-v23.md).
Measure lines 05/06/07 cross land by design (island measures, end ticks, no arrowheads).
