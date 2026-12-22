# Geography checks v19 (build pass; final in package) — automated, NE 10m land point-in-polygon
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
| 20 | WESTERN HILLS | -83.80,22.60 | land | land | YES |
| 20 | ESCAMBRAY | -80.05,21.92 | land | land | YES |
| 20 | SIERRA MAESTRA | -76.75,20.30 | land | land | YES |
| 21 | SIERRA MAESTRA | -75.90,20.28 | land | land | YES |
| 22 | ESCAMBRAY MOUNTAINS | -79.72,21.82 | land | land | YES |
| 23 | WESTERN HILLS | -83.25,22.42 | land | land | YES |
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
Shot 12 (v19): Havana dot at source px (1095,1085) under the map's own vertical
"PORT OF HAVANA" lettering (grid-checked); v18 dot (985,1148) sat at Mariel,
~110 source px (~40 km) west. Crop src x40..3620, y880..2240: west tip, Cape
Maisi and the eastern southern coast + its lettering all inside frame — whole
island claim now true. Dashed route src y942..1002, north of the coast in open
sea, dipping toward the port, home north-east, clear of headline.
Shot 17 (v19): Sentinel crop bbox lon -81.50..-81.01, lat 21.98..22.26
(sentinel-stac-chosen.json, scene S2B_17QME_20260213_0_L2A). Playa Giron
~22.06N 81.03W (maps/shots-8-28/LICENCES.md) -> source px (2456,982) -> frame
px (1884,771): the town visible at lower right, eastern shore. Arrow frame pts
(1580,1085)->(1640,960)->(1740,860)->(1848,790) stay in dark bay water, head at
the Giron shore. Playa Larga ~22.28N 81.19W is above crop top (22.26N): not
shown, not marked. BAY OF PIGS plate centre (1360,560) over bay water.
Shot 15 (v19): label exactly "28 km land border (line approximate)".
Shots 20/23 (v19): western-hills shading amplified from the CC0 source
elevation pattern (west window only), thin-line elevation median-capped so
province borders stay flat; 20 WESTERN HILLS anchor (-83.80,22.60) on shaded
ground (table above), 23 hills visible around marker (-83.72,22.62).
Measure lines 05/06/07 cross land by design (island measures, end ticks, no arrowheads).
