# Claude verdict — Cuba v21 EARLIER INCOMPLETE COMMIT (exact text, saved whole 22 Dec 2026)

**NOT the v21 gate verdict.** Source chat https://claude.ai/chat/82015a9b-7881-3a83-8908-37a9dad9ee92 ("Cuba v21 Claude re-review"), user message 2:35 PM PKT, Claude reply 2:36 PM PKT 22 Dec 2026, model shown Sonnet 5.6 Medium. It judged pinned commit e5f25cbe48ac193a7167a1c1704a274fbdab5ec5 — an earlier incomplete upload (only 8 root files; frames-full/animation-states/clip were still v20). The complete v21 package was later uploaded at pinned commit fb7b2bffc67122400ec76eb7e11d53f428e21ed8 and sent in the main Claude chat https://claude.ai/chat/8882fba6-e2ec-3a0e-938c-ef4915b043b1 at ~2:40 PM PKT; that reply paused on the free limit ("Paused when your free usage ran out. Continue to pick up where Claude stopped." — Continue never clicked), so no verdict on fb7b2bff exists. Fetched read-only 5:26 PM PKT 22 Dec 2026; no limit notice in the earlier chat.

Status/tool lines shown above the verdict, exactly: "Reading the memory notes and preparing to clone the repository." / "I'll pull the pinned commit and first confirm what I can actually see, then check the changed frames." / "Ran 5 commands, read 5 files, and 2 more steps"

---

**v21: FIX. Not approved, so nothing goes to the owner.** The package at `e5f25cbe` does not contain the v21 full frames or animation states for shots 20 and 23.

**What I saw**

- **Both clean contact sheets.** Sheet 1 is identical to v20, and on sheet 2 only the 20 and 23 cells changed.
- `frames-full/20` and `23`, and all six animation states for those shots, are **the old v20 files**. Git shows them unchanged from `b67b732`, and their sizes don't match MANIFEST-v21. I opened full frame 20: no leader line and no credit.
- **No v21 clip.** I did no video check at 0.8s or 3s.
- The only v21 pictures of 20 and 23 are their 640×360 sheet cells, which I enlarged to inspect.

**Frame by frame**

| Shots | Verdict |
|---|---|
| 01, 02, 03, 04, 05, 06, 07, 07a, 08, 09, 10, 11 | PASS, carried (unchanged) |
| 12, 13, 14, 15, 16, 17, 18, 19 | PASS, carried (stills only for 14) |
| 20 | FIX |
| 21 | **NOT VERIFIED**: still unchanged, video fix unseen |
| 22 | **NOT VERIFIED**: same as 21 |
| 23 | **NOT VERIFIED**: looks fixed on the sheet |
| 24, 25a, 25, 26, 27, 28 | PASS, carried (unchanged) |

26 PASS, 1 FIX, 3 not verified.

**Shot 20**

- **Working:** "WESTERN HILLS" now sits in the sea, its leader lands on the range, the relief is stronger and the credit is on screen.
- **Fix:** soft province-border bands still cross the island and read as ridges, on a shot whose point is "mostly plain". Dark broken lines also show in the sea. Use your shot 23 method (DEM-only land, no CC0 border layer) and remove the sea lines.

**Shot 23:** the bands across the plain are gone, the hills read clearly and the credit is there. I need the real 1920×1080 frame and states before passing it.

**Package errors**

- `CLAUDE-VERDICT-V20.md` is listed and described as in the repo, but it's missing.
- `README.md` is still the v20 one, so the v21 statements you say are in it aren't there.
- `PREVIOUS-LEARNINGS-PROOF.md` is still headed v20 and proves nothing about v21.
- The attribution block is in `metadata-v21.md`, so that part is done.

**Resend**

1. The real v21 frames and states for 20 (after the fix) and 23.
2. The clip, compressed or split. If it still won't upload, send PNG frames taken from the v21 master at 0.8s and 3s into shots 14, 21 and 22.
3. The v20 verdict, a v21 README and a v21 proof file.
4. Check the uploaded files against the manifest **after** upload, not only in your workspace.

Still open: shot 25's named source, S5/S6/S7, Castro rights and resolution, JFK retrieval, B8/B9, and a human listen-through (especially the shot 19 splice). Audio is not cleared.

---

## Check against v22 package (17:27 PKT 22 Dec 2026, before upload/send)
- Shot 20 FIX (province-border bands + dark broken sea lines; use shot-23 DEM-only method): v22 shot 20 is DEM-only, CC0 proxy layer removed entirely — see review-repo-v22/GEOGRAPHY-CHECKS-v22.md + MANIFEST-v22.md. Sea-lines item: verify on frame 20 before send (recorded in run report).
- 21/22 NOT VERIFIED (video fix unseen): v22 clip + clip-frames/21,22 at 0.8s/3s from encoded master included; 21/22 unchanged from v21 full package fb7b2bff.
- 23 NOT VERIFIED (need real frame+states): real v21 frame 23 + states already in repo at fb7b2bff, unchanged in v22; included in v22 package locally, upload if changed/new vs repo head.
- Package errors: v22 package carries CLAUDE-VERDICT-V15..V20, README v22, PREVIOUS-LEARNINGS-PROOF v22, metadata-v22 attribution. This earlier-commit verdict file to be added to the upload set.
- Resend 2 fallback (PNG frames 14/21/22 if clip won't upload): clip v22 (19.1 MB) is in upload set; clip-frames cover 20/21/22. Shot 14 clip frames not in package — add if clip upload fails, or extract before send.
- Resend 4: verify uploaded tree against manifest after upload, before sending Claude the pinned commit.
