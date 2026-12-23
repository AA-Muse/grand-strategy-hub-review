# Claude Cuba v29 + Svalbard v3 — verdict (FIX both)
Sent Thu 24 Dec 2026 00:26-00:29 PKT, ONE fresh message, Continue/Retry NOT clicked,
chat https://claude.ai/chat/2076a271-3537-3ad6-96d0-f6d0921d4759
Pinned commit: f7a31d5766f7a9657b7892bd5b01161e4821ecfb
Send text: CLAUDE-SEND-V29-SVALBARD-V3.md
Reply completed, no limit pause. Nothing published. Audio not listened to / not cleared, human listen owed.

Exact reply whole as received:

I can reach the pinned commit. I’ll run down a jump I found in the Cuba clip around 181s, then check the Svalbard frames.

**Cuba v29: FIX (2 items). Svalbard v3: FIX (4 items).**

I can see the pinned commit `f7a31d5766f7a9657b7892bd5b01161e4821ecfb`. **I listened to nothing.**

#### Cuba v29

| Item | Ruling |
| --- | --- |
| Native 30 fps | **PASS**: review clip is 30/1, 9240 frames, no consecutive duplicates |
| 30 fps lesson in proof | **PASS**, on your section 14 report |
| Pain lines, dimming, pill, end CTA | PASS on sampled frames |
| Transitions | **FIX** |
| Push-in framing | **FIX** on shot 17 |

Fix list

1. **181.17s, shot 21 to 22:** Sierra Maestra hard-cuts to Escambray, although the timings declare an overlap. Restore the eased 0.6 s crossfade. The same cut is in v28, and I missed it.
2. **Shot 17:** the push-in leaves the Playa Girón dot half off the right edge. Adjust this shot’s zoom or centre so the dot stays fully inside.

The review clip measures −14.0 LUFS / −2.6 dBTP. The 1080p master isn’t in the repo, so its figures rest on your report.

#### Svalbard v3

| # | Item | Ruling |
| --- | --- | --- |
| 1 | 3, 21, 22 false land | PASS |
| 2 | Hook clip, fixed credits | **PASS**: 30 fps, −14.2 LUFS / −2.1 dBTP |
| 3 | 16 Kola colour | **FIX** |
| 4 | 15 ice | **FIX** |
| 5 | 19 arrow south | PASS |
| 6 | 23 label | PASS |
| 7 | 11 UAE plate | PASS |
| 8 | 24 closing view | **FIX**, regression |
| 9 | Map count | **PASS**: 21, or 20 with 24 collapsed |
| 10 | 6, 8 plates | PASS |
| 11 | 9, 10, 12 edges | **FIX** |
| 12 | Proof rewrite | **PASS**, update after these fixes |

Fix list

1. **24 (worst):** most of mainland Norway and the Kola coast have vanished into sea, land ends in straight rectangular edges, Svalbard and the zone run off the top, and plates cover the southern zone. Render land across the whole frame, show all of Svalbard and the zone with margin, keep Norway clearly visible, and put the plates over open sea.
2. **16:** the land is still covered in soft, round blue-grey halos with no shorelines. They look like mask bleed, not lakes. Apply the sea mask only outside the real coastline and leave the land pixels untouched.
3. **15:** a large part of the frame is pure white with no detail. Reframe west so the burnt-out ice is out of shot, or use another scene.
4. **9, 10, 12:** clipped text fragments remain above the headings, and 10’s mid state slices through a line of text. Crop on whole lines.

#### Seen and not seen

- **Cuba:** sampled frames from every shot, transition-jump analysis, clip data and loudness.
- **Svalbard:** the key changed end and mid states, and sampled hook-clip frames.
- **Not verified:** full playback by eye, audio, the 9.819s timing, licences or the NYT source.

#### Still open

- Human listen (both)
- Owner’s yes on rendered base maps (both)
- Castro residual-risk acceptance (Cuba)
- BY-SA decision for shots 2, 11 and 14 (Svalbard)
- ChatGPT gate after my PASS

No picture lock, and nothing gets published.
