# Geography checks v20 — automated, NE 10m land point-in-polygon — automated, NE 10m land point-in-polygon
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
| 20 | WESTERN HILLS | -83.55,22.70 | land | land | YES |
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
Shot 12 (v20): only the "treasure route home" plate moved, from frame centre
(1350,262) to (1080,322) — below the dashed line (dashes y~210-240, arrowhead
tip ~1437,236), clear of arrowhead and dashes, verified full-size. Havana dot
(source px 1095,1085, PORT OF HAVANA lettering), route and whole-island crop
unchanged from v19 PASS elements.
Shot 15/17: unchanged from v19 (PASS): "28 km land border (line approximate)";
arrow into Bahia de Cochinos to Playa Giron ~22.06N 81.03W, eastern shore.
Shots 20/23 (v20): western-window boost REMOVED. Shading by real elevation:
DEM = AWS Terrain Tiles terrarium z10 (SRTM-derived; registry.opendata.aws/
terrain-tiles; elevation=(R*256+G+B/256)-32768), tiles x270-301 y443-455.
Tint/hillshade blend factor 0 at DEM <=80 m rising to 0.88 at >=350 m, applied
island-wide on 20 and across the 23 crop — no geographic window. DEM contains
no province borders, so borders stay flat (base CC0 proxy borders remain
median-capped as in v19). DEM sanity: Pico Turquino (-76.835,19.989) 1,933 m
(named 1,974 m); Pico San Juan (-80.13,21.98) 979 m (named ~1,140 m).
Sampled evidence (DEM metres; frame RGB 7x7 mean at that lon/lat):
| Place | lon,lat | DEM | v19 frame20 | v20 frame20 | v19 frame23 | v20 frame23 |
|---|---|---|---|---|---|---|
| Organos ridge | -83.80,22.60 | 306 | (175,148,68) tan | under label plate | (91,65,38) brown | (156,129,78) tan |
| Rosario ridge | -83.16,22.73 | 647 | under plate | (155,134,63) tan | (237,212,170) pale peak | (205,149,91) tan |
| Southern plain | -83.60,22.35 | 27 | (175,151,91) tan | (171,202,142) pale | (163,153,94) tan | (139,173,113) pale |
| Southern plain E (v19 23 label site) | -83.25,22.42 | 10 | (174,150,91) tan | (171,202,142) pale | (188,158,70) tan | (139,173,113) pale |
| Guanahacabibes (western tip area) | -84.40,21.95 | 11 | (209,198,124) tan | (182,218,151) pale | (151,158,103) tan | (139,171,117) pale |
| Havana lowland | -82.37,23.11 | 17 | (184,215,148) pale | (182,214,147) pale | (140,177,112) pale | (142,178,114) pale |
Label centres on the range by DEM: 20 WESTERN HILLS (-83.55,22.70) 249 m
(Sierra de los Organos); 23 WESTERN HILLS (-82.98,22.83) 343 m (Sierra del
Rosario), clear of the PINAR DEL RIO HILLS plate (v20 full-size check).
Caption "Pale = flat or rolling plain" on 20: southern plain and western tip
now sample pale (above), ranges sample tan/brown — true in the west.
Measure lines 05/06/07 cross land by design (island measures, end ticks, no arrowheads).
