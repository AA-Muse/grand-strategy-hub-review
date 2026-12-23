# Geography checks v28 (build pass; final in package) — automated, NE 10m land point-in-polygon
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
| 07a | YUCATAN CHANNEL | -84.33,20.15 | water | water | YES |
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
Measure lines 05/06/07 cross land by design (island measures, end ticks, no arrowheads).

## v27 corrections (Claude v26 verdict)
- Base clean EVERY Map frame (01,02,03,04,05,06,07,07a,08,09,10,11,16,19,
  20,21,22,23,24,25,25a,27,28): root cause was the CC0 proxy colour ramp
  (inland-water blue patches over Escambray, dark_line eastern smears,
  relief-alpha sea dashes incl. 07a and shot 01). Cuba-region land now
  DEM-only dark ramp (terrarium z10 mosaic x270-301 y443-455, rebuilt
  23 Dec 2026 after /tmp loss; sanity: Pico Turquino DEM 1,933 m, Pico
  San Juan 979 m, Havana 17 m), sea flattened to per-row median gradient
  + graticule, land under NE mask only, coastline casing redrawn.
  Zoom proof in base-clean-zooms/ (01,03,05,07a,16,19,27); all 30 frames
  inspected on contact sheets, fault regions zoomed.
- Arrowheads single outline (all casing first, then all fills; no neck
  line): 01,04,07a x3,08,09,10,11 x3,17,24,25,25a,28 - 16 heads,
  arrowhead-zooms/.
- 07a YUCATAN CHANNEL label +30px right: centre lon -84.55 -> -84.33
  (0.22 deg x 135.4 px/deg = 29.8 px), still water (table above), clear
  of the arrowhead (base-clean-zooms/07a, arrowhead-zooms/07a-b).
- Closed items kept: shot 19 Guanajay 22.93N 82.69W + sea clean; shot 23
  credit 250px left; shot 25 grey arrow + timed plates; LOC PDF.
- Label/lane/straits checks rerun in build_v27: 45 label checks, 0 bad;
  15 lane checks, 0 land samples; straits checks clean (build log).

## v28 corrections (Claude v27 verdict)
- Shots 21/22 re-rendered from the same DEM elevation data as 20/23
  (relief_dem_only, terrarium z10 mosaic x270-301 y443-455 rebuilt
  23 Dec 2026 after /tmp loss; sanity Pico Turquino DEM 1,933 m, same
  as v27). The CC0 physical-map proxy layer with hard stepped
  province-border ridges is removed; on-screen credit corrected to
  "Elevation: Terrain Tiles (Tilezen/Mapzen, AWS Open Data)" /
  "SRTM terrain data courtesy of the U.S. Geological Survey"
  (bottom-right, same lines as 20/23). Zoom proof:
  base-clean-zooms/21-base-clean-zoom.jpg, 22-base-clean-zoom.jpg.
- Shot 27 plate exact: "Dec 2026: U.S. now Cuba’s ‘sole source of
  outside fuel’ (private sector only) — NYT, 16 Dec 2026"
  (base-clean-zooms/27-plate-zoom.jpg).
- Everything Claude passed kept: hook oil plate/dim/pill held to
  10.0s, flat-map base clean, single-outline arrowheads, 07a label,
  shots 18/19/23/25. Label/lane/straits checks rerun in build_v28:
  45 label checks, 0 bad; 15 lane checks, 0 land samples.
- Unchanged frames re-rendered from the rebuilt DEM mosaic differ from
  v27 by at most a few JPEG levels (mosaic rounding); only 21/22/27
  frames-full are pushed over the v27 repo copies, so every other
  frames-full file in the repo stays byte-identical to what Claude
  passed. Animation states are pushed complete for v28 (repo states
  were still v26).
