# Cuba v27 — previous-learnings proof (each carried lesson, with v27 evidence)

Per Claude v26 verdict: the v26 PREVIOUS-LEARNINGS-PROOF file was 0 bytes
(disk quota), and the owner requires proof of each carried lesson. This
document is the real contents for v27. Lessons are the locked Grand
Strategy Hub production rules; evidence is what is actually in the v27
build/package, not a claim of PASS. No PASS is claimed for v27.

## 1. First 10 seconds: pain points first, then CTA, end CTA (user hard rule 22 Dec)
Kept, and repaired per Claude v26. Frame 1 is the blackout map (shot 03),
no splash. Exact pain VO: "In twenty twenty-six, Venezuelan and Mexican
oil shipments stopped. Aid agencies reported worsening blackouts."
Speech 0.40-6.73s. NEW in v27: a plate writes on as the first sentence
is spoken — "Venezuelan and Mexican oil shipments stopped — 2026"
(0.40-4.12s, sentence boundary measured from VO silence 3.718-4.203s in
file) — and the island dims (land x1.0 -> x0.42) as the second sentence
is spoken (4.60-6.73s), caption writing with it. Subscribe pill writes
6.80-7.55s and is held FULLY visible until 10.0s (v26 dissolved it at
~7.7-8.0s in the crossfade; v27 extends the opening +2.4s, crossfade
10.0-10.6s into shot 01). End CTA kept on shot 28 (SUBSCRIBE pill +
"Close enough to squeeze. Too large to simply control."). Spoken CTA
after B2 kept (shot 07a). Evidence: cuba-opening-v27.mp4 (first 14s),
clip-frames/03-at-*.jpg timed frames, timings-v27.json.

## 2. Previous lessons continue, never reset; regressions fail
Closed items stayed closed in v27 and were not re-opened: shot 19
Guanajay marker at 22.93N 82.69W with sea dashes gone; shot 23 credit
both lines 250px left, clear of the north coast; shot 25 grey stopped
arrow with tariff plate at "days later" (local 2.70s) and March plate at
"By March" (local 8.34s); Castro LOC item PDF in package, credit
unchanged. Unchanged photo/historic frames 12/13/14/15/18/26 are
byte-identical copies from the v26 package. Everything else changed
only where Claude v26 ruled (hook, base clean, arrowhead outline, 07a
label, shot-27 freeze plate).

## 3. No splash delaying the story; opening frame carries the story
Frame 1 = shot 03 blackout map with headline writing on; pain VO starts
at 0.40s. No logo/splash sequence anywhere.

## 4. ALL text written/animated, nothing pops
Every plate writes on left-to-right (plate_frac reveal), arrows draw on
along their path, markers appear after plates start. Shot-25 timed
plates and the new hook plates (oil plate, caption) write on at their
spoken words. Animation states (start/mid/end) for all 30 shots in
animation-states/ prove the write-on states.

## 5. Arrows D reduced-glow lanes, drawn on; single-outline arrowheads
White-core tapered lanes with reduced gold glow and dark casing, drawn
on along the route, sea routes only. NEW in v27 per Claude v26: one
outline around shaft and head together — all casing drawn first, then
all fills — so no dark line cuts across the neck (v26 drew head casing
after shaft fill). Applied to every arrow shot: 01, 04, 07a (x3), 08,
09, 10, 11 (x3), 17, 24, 25, 25a, 28. Evidence: arrowhead-zooms/.
Static lane + travelling token principle kept (no chevrons/glow pulse
inside the lane — tested 21 Dec, not better, not applied).

## 6. Every scene animated, smooth longer transitions
Each shot: plates/arrows animate over ~1.4s, then a slow 1.00->1.04
push-in; 0.6s crossfades between shots (shot 21 excepted as before).
No frozen stills held without motion; no Ken Burns on slides (this
video is map/photo based, no Canva slides).

## 7. At least 20 honest distinct maps/views for ~5 minutes, balanced time
30 segments, 22 distinct views on the honest count (shared island-extent
family counted once, 24/25a once, 01/28 callback once) — see
map-plan-v27.md. No cropped-view inflation. Screen time balanced by
sentence (timings-v27.json); longest shot 28 is the closing summary +
end CTA + 10s music tail.

## 8. Sentence-by-sentence voice-visual match; leader images as named
Shot list matched to what the voice names (script-v10.md production
notes): lanes named in B3 each get their own shot (08/09/10) then all
three (11); Castro portrait (18) when named; Platt text (14) for the
Platt Amendment; Guantanamo inset (15) then whole-island split (16);
missile areas (19) for October 1962; ranges (21/22/23) as named;
tanker lanes (24/25a/25) for the fuel sentences; dated plates (27) for
the attributed claims. NEW: hook first sentence now has its oil plate
and second sentence its dimmed island (Claude v26), so every hook
sentence has a visual.

## 9. Real maps, no custom maps; geography verified
Natural Earth 10m (public domain) coastline/labels, LOC 1855/1898 maps,
Platt statute scan, Sentinel-2 frames with Copernicus notice, Castro
LOC portrait. Label plate centres anchored by lon/lat and checked
against NE land; sea lanes sampled in water; Florida Straits lanes
checked against the deep-water waypoints. Evidence:
GEOGRAPHY-CHECKS-v27.md (45 label checks, 15 lane checks, 0 bad).
NEW base clean (Claude v26): Cuba-region land is now shaded from the
DEM only (AWS Terrain Tiles terrarium z10, SRTM-derived) with a dark
olive->tan ramp — the CC0 proxy layer that carried blue lake patches,
dark smears and sea dashes no longer exists on any Map frame, including
previously "unchanged" 05 and 16. Sea flattened, coastline casing
redrawn. Elevation attribution in the description (metadata-v27.md)
and on screen on shots 20/23 as before.

## 10. Readable text, no label collisions
Plates sized 32-104px at 1920x1080 with dark backing; geography labels
beside their lanes. NEW: 07a "YUCATAN CHANNEL" moved ~30px right off
the arrowhead (Claude v26). Shot-23 credit clear of the coast (closed
item, kept).

## 11. Voice and loudness
Magnus voice as recorded (opening pain speed 130 = 130.3 wpm, B8 speed
81 = 132.2 wpm, rest speed 88 takes); actual wpm verified, not the
parameter. Opening VO gained +0.33 dB so its integrated loudness
matches the next sentence (-23.66 -> -23.33 LUFS measured; Claude v26
flagged the 12s opening clip at -15.0 vs master -14.0 — that gap is
the music-only pill hold inside a short clip, not a quieter voice;
VO levels now match). Master loudness QC -14 LUFS, peak <= -2 dBTP
(measured values in MANIFEST-v27.md). Music YouTube Audio Library
only, ducked under VO, 10s tail fade. Human listen still owed —
audio is NOT cleared.

## 12. SEO standard on every long
Title 87 chars, tags 485/500, 5 cards to published videos, AI
disclosure No (metadata-v27.md). Thumbnail v3 unchanged (ChatGPT gate
item, not re-judged here).

## 13. Claims discipline
Contested 2026 claims attributed with source + date on screen; fuel
share and bpd never stated together; B8/B9 freeze-rechecked 23 Dec
2026 (FREEZE-CHECK-v27.md) with the Dec 2026 sole-source development
acknowledged by dated NYT plate on shot 27, no VO change, no bpd.

## Honest gaps (not cleared by this build)
Human listen (incl. shot-19 splice and hook), owner confirmation of
the rendered base maps (now DEM-shaded — please judge the new base),
Castro residual rights-risk acceptance, Claude PASS on these fixes,
ChatGPT thumbnail/retention gate. Nothing published or uploaded.
