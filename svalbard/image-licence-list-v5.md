# Svalbard — image & licence list v5 (23 Dec 2026, Claude v26 build-for-review)

Claude v26 verdict whole: `../cuba-2026/reviews/CLAUDE-VERDICT-V26-2026-12-23.md`
(Svalbard section): "Yes, build the frames… no picture lock." This v5 is the
licence list for the frames package `review-frames-v1/` (24 shots, 20 counted
distinct views + margin slots 3/11/21/22 now rendered as backups).
**Build for review only. No picture lock, no PASS claimed, nothing published,
nothing sent to Claude in this pass.**

## Owner flags (decision owed, not decided here)
1. **CC BY-SA share-alike.** Shots 2, 11 and 14 use CC BY-SA images
   (Andre Shutterbird CC BY-SA 4.0; Дмитрий-5-Аверин CC BY-SA 3.0;
   Dmitrii Rusanov CC BY-SA 4.0). Claude v26: "Tell the owner that using
   BY-SA images in an edited video may carry share-alike obligations."
   Adapted frames are credited with author + licence + changes indicated
   on screen and below. Whether the owner accepts share-alike obligations
   for the edited video, or wants these replaced, is the owner's call.
2. **Rendered maps — owner's yes still owed.** Shots 3/21/22 are team renders
   of Kartverket official polygons over Natural Earth / Kartverket land;
   Sentinel/NASA views are team-processed imagery with labels/lanes.
   Build-for-review only until the owner confirms rendered maps.
3. **Human listen still owed** (hook measurement is silence-detected, not
   ASR/ear-verified).

## Claude v26 conditions — how each is met in the frames
- **#1/#24 reframe, no seams:** re-produced wider (see Reframe proof in
  `review-frames-v1/README.md`): #1 centre 19.5°E 78.60°N, 1,080 km-wide
  frame (was 760 km, Nordaustlandet clipped); #24 centre 24.5°E 73.90°N,
  2,950 km-wide frame (was 2,500 km, Svalbard clipped at top). Feather-
  blended tile mosaic + ocean fill (land-mask), verified full-size.
  Bjørnøya is not in the #1 frame by design (it appears in shots 3/4/24);
  no subject land is intersected by the #1/#24 frame edges.
- **#5 distances:** on screen "about 840 km" and "about 1,300 km to the
  North Pole"; script-v3 spoken line matched (change noted for Claude).
- **#8 "1919":** not in voice, not in any overlay, title block not shown
  legibly. No independent source found; plate's own printed date exists
  but is not claimed. Detail: `licence-checks-v5-input.md`.
- **#6/#14 sentence match:** #6 1596 plate → 1598 "the New Land" plate →
  "Het nieuwe land" detail. #14 "BARENTSBURG — 2022" plate first, then
  Arktikugol / about 40 km / output shrinking.
- **Credits:** author + licence on screen for every CC BY / BY-SA item
  (shots 2, 11, 14, 18, 20, 3/21/22 Kartverket), plus this list.
- **Cuba lessons:** single-outline Arrows D (casing polygon first, fill
  after, no neck line — shots 5/17/19), pill writes on at 0:10 and held
  fully visible through CTA slot, visual plate for every hook sentence,
  label-collision check on contact sheets, zero empty files (manifest
  diff-verified).

## The 24 shots — source, rights, credit
Counted 20: 1,2,4,5,6,7,8,9,10,12,13,14,15,16,17,18,19,20,23,24.
Margin backups rendered: 3,11,21,22 (not counted in the 20 until Claude
assigns; shot 3 also carries hook sentence 3 + CTA pill).

| # | Source | Author / date | Rights (exact) | On-screen credit |
|---|---|---|---|---|
| 1 | Sentinel-2 L2A TCI tiles, Earth Search STAC, our mosaic | Copernicus, Jul–Aug scenes (meta json) | Copernicus: adapted = "Contains modified Copernicus Sentinel data [year]" | Contains modified Copernicus Sentinel data [years] |
| 2 | https://commons.wikimedia.org/wiki/File:Barentsburg,_late_Winter.jpg | Andre Shutterbird, 2016-03-26 | CC BY-SA 4.0, https://creativecommons.org/licenses/by-sa/4.0 | "Barentsburg, late Winter" by Andre Shutterbird, CC BY-SA 4.0, via Wikimedia Commons, cropped |
| 3 | Kartverket "Norges maritime grenser" GML, Fiskevernsone polygon; land Natural Earth 10m + Kartverket Landareal | Kartverket, dataset updated 11 Apr 2025 | Kartverket free products CC BY 4.0, credit ©Kartverket (metadata constraint link also cites CC BY 3.0 NO — discrepancy flagged); Natural Earth public domain | Fisheries Protection Zone: ©Kartverket, CC BY 4.0; land: Natural Earth / ©Kartverket |
| 4 | https://en.wikipedia.org/wiki/File:Arctic_big.svg | CIA, 2007 | "This image is in the public domain because it contains materials that originally came from the United States Central Intelligence Agency's World Factbook." | Courtesy: CIA World Factbook, 2007, public domain, cropped |
| 5 | NASA GIBS BlueMarble_NextGeneration Aug 2004, warped LAEA | NASA Earth Observatory | NASA material, acknowledge source, no implied endorsement | NASA Earth Observatory / Blue Marble (Aug 2004), via NASA GIBS |
| 6 | https://commons.wikimedia.org/wiki/File:Kaart_van_het_Noordpoolgebied,_1598_Beschrijvinghe_van_de_drie_seylagien_door_de_Hollanders_gedaan_(..)_door_Willem_Barendsz_(titel_op_object),_NG-800.jpg | Baptista van Doetecum after Cornelis Claesz / Willem Barentsz, 1598, Rijksmuseum NG-800 | CC0, "Creative Commons Zero, Public Domain Dedication", http://creativecommons.org/publicdomain/zero/1.0/deed.en | Willem Barentsz chart, 1598, Rijksmuseum NG-800, CC0 |
| 7 | https://commons.wikimedia.org/wiki/File:Traankokerijen_bij_het_dorp_Smerenburg_Rijksmuseum_SK-A-2355.jpeg | Cornelis de Man, 1639, Rijksmuseum SK-A-2355 | CC0 1.0 Universal Public Domain Dedication ("copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission"); Commons API LicenseShortName "Public domain" | Cornelis de Man, 1639, Rijksmuseum SK-A-2355, CC0, cropped |
| 8 | https://www.nb.no/items/3234506b87527f5f2da813b84adc55b0 (URN:NBN:no-nb_digibok_2017091207062) | Gunnar Isachsen, "SPITSBERGEN" 1:2,000,000, in Spitsbergen-Norge (1921) | NB catalogue `"isPublicDomain":true,"license":"publicdomain"`; https://www.nb.no/lisens/#public-domain (outside-Norway/moral-rights caveats) | "Spitsbergen" map by Gunnar Isachsen, via Nasjonalbiblioteket, public domain |
| 9 | U.S. Statutes vol.43 p.1894, Art.1 — https://www.govinfo.gov/content/pkg/STATUTE-43/pdf/STATUTE-43-Pg1892.pdf | Svalbard Treaty 1920 | 17 USC 105 / govinfo public-domain basis (Claude-accepted) | Svalbard Treaty, U.S. Statutes at Large vol. 43, via GovInfo, public domain |
| 10 | Statutes vol.43 p.1895, Arts.2–3 | as above | as above | as above |
| 11 | https://commons.wikimedia.org/wiki/File:Svalbard_signatories.svg | Дмитрий-5-Аверин, 2012, current version 2026-04-10 (incl. Turkey 2024, UAE 2026) | CC BY-SA 3.0, https://creativecommons.org/licenses/by-sa/3.0 | "Svalbard signatories" by Дмитрий-5-Аверин, CC BY-SA 3.0, via Wikimedia Commons, framed |
| 12 | Statutes vol.43 p.1899, Art.9 | as #9 | as #9 | as #9 |
| 13 | https://science.nasa.gov/photojournal/longyearbyen-svalbard-norway/ PIA10626 | Acquired 12 Jul 2003 | NASA material, acknowledge source | NASA/GSFC/METI/ERSDAC/JAROS, and U.S./Japan ASTER Science Team |
| 14 | https://commons.wikimedia.org/wiki/File:Barentsburg_view.jpg | Dmitrii Rusanov, 2022-07-16 | CC BY-SA 4.0, https://creativecommons.org/licenses/by-sa/4.0 | "Barentsburg" by Dmitrii Rusanov, CC BY-SA 4.0, via Wikimedia Commons, cropped |
| 15 | Sentinel-2 mosaic (as #1) | Copernicus | as #1 | Contains modified Copernicus Sentinel data [years] |
| 16 | Sentinel-2 mosaic (as #1) | Copernicus | as #1 | as #15 |
| 17 | NASA Blue Marble Aug 2004 (as #5), route schematic lane | NASA | as #5 | NASA Earth Observatory / Blue Marble (Aug 2004), via NASA GIBS; route schematic |
| 18 | https://commons.wikimedia.org/wiki/File:Svalbard_Satellite_Station_2015-03-23_01.jpg | Bernt Rostad, 2015-03-23 | CC BY 2.0, https://creativecommons.org/licenses/by/2.0 | Bernt Rostad, CC BY 2.0, via Wikimedia Commons, cropped |
| 19 | Sentinel-2 mosaic (as #1), approximate cable lane | Copernicus | as #1 | as #15 |
| 20 | Jakobsson et al., Sci Data 11, 1420 (2024), Fig.1 — https://link.springer.com/article/10.1038/s41597-024-04278-w | Jakobsson et al., 21 Dec 2024 | "This article is licensed under a Creative Commons Attribution 4.0 International License… give appropriate credit… provide a link to the Creative Commons licence, and indicate if changes were made." http://creativecommons.org/licenses/by/4.0/ | Jakobsson et al. (2024), IBCAO Version 5.0, CC BY 4.0, figure framed, panel (a) highlighted |
| 21 | Kartverket Fiskevernsone + NorgesØkonomiskeSone polygons; land as #3 | Kartverket | as #3 | Zones: ©Kartverket, CC BY 4.0; land: Natural Earth / ©Kartverket |
| 22 | Kartverket Kontinentalsokkel + Fiskevernsone + Territorialfarvann; land as #3 | Kartverket | as #3 | Shelf/zones: ©Kartverket, CC BY 4.0; land: Natural Earth / ©Kartverket |
| 23 | Sentinel-2 mosaic (as #1) | Copernicus | as #1 | as #15 |
| 24 | Sentinel-2 mosaic (as #1), reframed wider | Copernicus | as #1 | as #15 |

Kartverket dataset: https://kartkatalog.geonorge.no/metadata/norges-maritime-grenser/e106adf4-c9d8-4fce-a9b5-7886a4126d23
GML downloaded from Geonorge ATOM feed (Basisdata_0000_Norge_25833_NorgesMaritimeGrenser_GML.zip,
EPSG:25833); polygons rendered unaltered in geometry (line weight/dash and
fill tint only). No hand-drawn 200-mile circle anywhere. NPI orthophoto
(CC BY-NC) not used. Marine Regions EEZ polygon not used (would mislabel FPZ).

## Honest gaps
- Owner's yes on rendered maps owed; BY-SA share-alike decision owed;
  human listen owed; Claude PASS on frames owed, then ChatGPT
  thumbnail/retention/hooks. No publish before all gates.
- #20 figure is 1900px wide whole; panel (a) alone ≈1080px, so the whole
  figure is framed with panel (a) highlighted rather than upscaled.
- Sentinel wide views are tile-preview resolution (≈320 m/px) feather-
  blended; land detail is softer than full COG at #1/#24 frame widths.
  Scene lists/years: `assets/sentinel-seamless-meta.json`.
- #15/#16/#23 seamless bases: ocean-fill post-process of existing
  full-res COG mosaic bases (same centre/width, scenes/years in
  `assets/sentinel-seamless-meta.json`); #16 thumbnail re-produce
  blocked 23 Dec when the S3 tile host became unreachable.
- Kartverket metadata constraint link cites CC BY 3.0 NO while Kartverket
  terms page states CC BY 4.0 for free products; credit given as
  ©Kartverket, CC BY 4.0 per terms page — flagged for Claude/owner.
