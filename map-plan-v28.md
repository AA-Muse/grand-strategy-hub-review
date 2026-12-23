# Cuba map plan v28 — distinct views, honest count
30 segments (01-28 + 07a + 25a). Same shots/extents as v20 — distinct count unchanged.
Distinct count, honest basis: **22 distinct views** counting the shared island-extent
family (03/05/07/16/19/20/27) once, 24/25a once, and 01/28 callback once — matching
Claude's v15 count of ~22 including documents and photo. Not 24.
Distinct sources (8): Natural Earth 10m (public domain) + DEM terrain shading
(AWS Terrain Tiles terrarium z10 on every Map frame's Cuba-region land;
v28: shots 21/22 re-rendered from the same DEM elevation data as 20/23 —
the CC0 Cuba physical relief layer is gone from every frame);
LOC Map of Cuba 1855 (12); LOC 1898 Goff war map (13); Platt Amendment, U.S.
Statutes at Large 1901 p.897 scan (14); Copernicus Sentinel-2 Guantanamo
9 Dec 2026 (15); Castro LOC ppmsc.03256 (18, v25: 4300x4792 original swapped in; rights evidence + residual risk in CASTRO-LOC-EVIDENCE-v25.md);
Sentinel-2 Bay of Pigs 13 Feb 2026 (17); Sentinel-2 Havana Bay 16 Feb 2026
(26). Sentinel notice on every Sentinel frame. Elevation: AWS Terrain Tiles
terrarium z10 DEM (SRTM-derived) on every Map frame (v27), credit on screen
on 20/21/22/23 and full required attribution in the description (metadata-v28.md).
Geography method: label plate centres anchored by lon/lat, checked vs NE 10m land;
sea lanes sampled in water; Florida Straits lanes additionally checked against
Claude's deep-water waypoints (GEOGRAPHY-CHECKS-v23.md).
Arrows D: tapered lanes (white core, dark casing, soft amber halo behind
the lane — Claude v27 sees no glow, wording corrected — triangular
head), drawn on, sea routes only; measures 05/06/07 end ticks, no arrowheads.
Shot 12 exception: dashed sepia-gold period-style route on the 1855 map, in the sea
north of the coast, past the Havana dot, home north-east. Label below the line
(v20, PASS, unchanged in v23).
Shot 15: dashed yellow perimeter labelled exactly "28 km land border (line
approximate)" around the lease/base area on the Sentinel frame; not a surveyed
boundary.
Shot 17: Arrows D lane from south open water into Bahia de Cochinos to Playa
Giron, eastern shore (~22.06N 81.03W; Sentinel crop lon -81.50..-81.01,
lat 21.98..22.26). Playa Larga (~22.28N) is north of the crop top and is not
marked.
Shot 20 (v23): WESTERN HILLS label in the sea (-83.95,23.55) with leader line
to Sierra de los Organos (-83.80,22.60, DEM 306 m); land shaded from the DEM
ONLY (terrarium z10, same method as shot 23 — CC0 proxy layer not used at
all on this shot; pale lowland ramp, hillshade damped to nil below 40 m);
southern plain + western tip pale/flat, caption true; terrain-tile/SRTM
credit on screen. Sea flattened to the base map's clean navy gradient +
faint graticule (v23): the dark broken sea arcs from warped CC0 relief
spill outside the NE coastline are removed; DEM land incl. neighbour
islands and coastline outline unchanged (GEOGRAPHY-CHECKS-v23.md).
Shot 23 (unchanged since v21): province border layer removed entirely — land shaded from DEM
only, no CC0 proxy layer; relief retained, plain pale, no border bands;
WESTERN HILLS centre on the range (-82.98,22.83, DEM 343 m); terrain-tile/
SRTM credit on screen.
Shots 21/22 (v28, Claude v27 FIX): re-rendered from the same DEM
elevation data as 20/23 (relief_dem_only, terrarium z10); the CC0
physical-map proxy layer and its hard stepped province-border ridges
are removed; on-screen credit corrected to the terrain-tile/SRTM lines
(bottom-right). Labels/marker/scale bar unchanged.
Scale bars from each map's own px/km; shot 04 bars true at map scale (145 km / 1,250 km).
Shot 19 (v26, Claude v25): GUANAJAY marker corrected to 22.93N 82.69W;
sea dashes + eastern blue-grey patches removed; plate "Ellipses:
approximate areas"; sites sourced in SOURCES-B8-SHOT19-SHOT25-v26.md.
Shot 23 (v26, Claude v25): terrain-tile/SRTM credit both lines shifted
250 px left (x1824->1574), clear of north coast.
Shot 25 (v26, Claude v25): grey stopped arrow (as 25a), tariff plate
writes at 'days later' (local 2.70s), March plate at 'By March'
(local 8.34s); title MEXICAN SHIPMENTS PAUSED;
"AP, 27 Jan 2026"; "Tariff order: 29 Jan 2026"; "As of March 2026:
Russian tanker admitted; some fuel to private firms".
Open gates, not cleared: human listen (audio NOT cleared, esp. shot 19
splice + new B8 splice/pace), Castro residual rights risk, freeze
recheck for events after March 2026, owner confirmation on rendered
base maps (11 Dec custom-map rule, Claude v25). Fuel share and
barrels-per-day never stated together.

Opening (v26, Claude v25): shot 03 blackout picture first, exact pain
VO ends 6.730s, subscribe pill writes 6.80-7.55s, then 01/02/04; old
blackout sentence removed; end CTA (28) kept. Distinct count unchanged
22 (03 moved, not duplicated; segment order 03,01,02,04,...).

Base clean (v27, Claude v26 verdict): EVERY frame on the NE/CC0 base cleaned,
including previously unchanged 05 and 16, plus 07a and shot 01. Root cause:
CC0 proxy ramp (source inland water = blue lake-like patches over Escambray,
dark_line province borders = eastern dark smears, warped relief alpha =
stray sea dashes). Fix: Cuba-region land shaded DEM-ONLY (dark olive->tan
ramp + damped NW hillshade), sea flattened to per-row median gradient +
graticule, land under NE mask only, coastline casing redrawn. Frames cleaned:
01,02,03,04,05,06,07,07a,08,09,10,11,16,19,20,21,22,23,24,25,25a,27,28
(all 23 Map-base shots; in v27 21/22 still pasted CC0 hillshade land
over cleaned sea — replaced by DEM-only land in v28). Photo/historic 12,13,14,15,17,18,26
are not on this base; 12/13/14/15/18/26 byte-identical from v26, 17 changed
only for the single-outline arrowhead. Zoom proof: base-clean-zooms/
(01,03,05,07a,16,19,27).
Arrowheads (v27, Claude v26): one outline around shaft+head together, all
casing first then all fills, no dark neck line - 01,04,07a(x3),08,09,10,
11(x3),17,24,25,25a,28. Zooms: arrowhead-zooms/ (16 heads).
07a (v27): YUCATAN CHANNEL label moved ~30px right off the arrowhead
(lon -84.55 -> -84.33 at 135.4 px/deg = 29.8px).
Opening (v27): oil plate writes 0.40-4.12s as first sentence spoken, island
dims 4.60-6.73s as second sentence spoken, pill held fully visible to 10.0s,
crossfade 10.0-10.6s; opening extended +2.4s, total 308.010s.
Shot 27 (v28, Claude v27): dated plate exact "Dec 2026: U.S. now Cuba’s
‘sole source of outside fuel’ (private sector only) — NYT, 16 Dec 2026",
no VO change, no bpd (FREEZE-CHECK-v28.md).
