# Svalbard — timings & hook proof (build-for-review frames v2)

## Hook (measured, Claude v26 accepted 9.819s)
Source: `../hook-measured-plan.md`, audio in `../vo-hook/`
(`hook-plus-cta-proof-speed81.mp3`, Magnus speed-81 take).
- S1 "Norway owns these islands." speech 0.114–2.316s in raw take;
  assembled timeline pain speech ends **9.819s ≤ 10.0s**.
- S2 "Yet Russia runs a town here." 2.476–4.797s raw.
- S3 "Norway may not build a naval base, and the seas are disputed."
  5.176–9.855s raw.
- Silence 9.819–10.217s; CTA speech "Subscribe — and see why." starts
  10.217s, span 2.339s (slot 0:10–0:13).
- Pill: writes on at **0:10.0** over moving shot-3 view
  (`frames/shot-03-pill-write.jpg`), fully visible and **held** through
  the CTA slot (`frames/shot-03-end.jpg (pill held through 0:13)`). Cuba lesson applied:
  pill does not dissolve early.
- Visual for every hook sentence: S1 plate on archipelago view, S2 plate
  on Barentsburg town, S3 plate + disputed FPZ outline.
- End CTA: "Subscribe for the next chokepoint." span 2.912s; pill held
  in shot 24 end state, music tail after VO at master build.
- First-10-seconds pain → CTA → end CTA (owner hard rule 22 Dec).
  Previous learnings continue, never reset.
- Caveat: sentence boundaries silence-measured; word-level timestamps
  not ASR-verified; **human listen still owed**.

## Shot timings (script-v3 slots, ~5:00 master estimate)
| Shot | Slot | Frame states |
|---|---|---|
| 1 | 0:00.0–0:02.2 | start/mid/end |
| 2 | 0:02.5–0:04.8 | start/end |
| 3 | 0:05.2–0:09.8 pain; pill 0:10.0–0:13 | start/mid/prepill/pill-write/end (pill held) |
| 4 | 0:13.0–0:25.4 | start/end |
| 5 | 0:25.4–0:38.2 | start/mid/end (lane draws) |
| 6 | 0:38.2–0:52.0 | start/mid/end (detail) |
| 7 | 0:52.0–1:03.0 | start/end |
| 8 | 1:03.0–1:17.7 | start/mid/end (detail) |
| 9 | 1:17.7–1:32.4 | start/end |
| 10 | 1:32.4–1:45.7 | start/end |
| 11 | 1:45.7–1:54.4 | start/end (margin) |
| 12 | 1:54.4–2:08.2 | start/end |
| 13 | 2:08.2–2:15.0 | start/end |
| 14 | 2:15.0–2:23.7 | start/end (2022 plate first) |
| 15 | 2:23.7–2:44.8 | start/mid/end (plates accumulate) |
| 16 | 2:44.8–2:57.2 | start/end |
| 17 | 2:57.2–3:09.6 | start/mid/end (lane draws) |
| 18 | 3:09.6–3:23.8 | start/end |
| 19 | 3:23.8–3:39.5 | start/mid/end (lane draws) |
| 20 | 3:39.5–3:50.9 | start/end |
| 21 | 3:50.9–4:07.0 | start/mid/end (margin) |
| 22 | 4:07.0–4:28.7 | start/mid/end (margin) |
| 23 | 4:28.7–4:43.8 | start/end |
| 24 | 4:43.8–5:00.5 | start/mid/end (end CTA pill held) |

All text written/animated on in states (plate reveal), nothing pops;
Arrows D lanes drawn on (frac states); transitions 1.2–1.6s smooth at
master build; sentence-by-sentence visual match per frames-manifest.json.
Full video render not in this package (frames deliverable; Cuba v27 has
render priority). No picture lock claimed.

## v2 hook clip (23 Dec 2026)
`hook-clip-v2.mp4`: 13.0 s, 1920x1080, 30 fps, every frame rendered
individually. Shot 1 (0-2.41 s) -> shot 2 (2.41-5.11 s) -> shot 3
(5.11-13 s); pain ends 9.819 s measured, pill writes on at 0:10,
fully visible and held through 0:13 (shot-03-end frame). Audio =
hook-plus-cta-proof-speed81 take, measured -14.07 LUFS / -2.17 dBTP.
No music yet; human listen still owed.
