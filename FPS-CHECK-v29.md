# Cuba v29 — fps check (master build/full-v29/cuba-full-v29.mp4)

ffprobe video stream: 1920x1080,
r_frame_rate 30/1, avg_frame_rate
30/1, nb_frames 9240,
duration 308.000s. Review clip
cuba-review-v29.mp4 960x540 r_frame_rate 30/1;
opening clip cuba-opening-v29.mp4 r_frame_rate 30/1.

Native render, not conversion: assemble_v29.py renders every output frame
continuously from the shot spec (base + plates + arrows + markers) at its
exact timestamp (fi/30). No frame duplication, no interpolation between the
old 9 discrete states (v28 sampled 9 states over each 1.4s transition and
quantised the hook/shot-25 specials to 0.125s steps; v29 removes both).
Plate/arrow transitions stay 1.4s, now eased (smoothstep); 0.6s crossfades
eased; 1.00->1.04 push-in continuous subpixel. End card: v28 jumped back to
the unzoomed frame and froze the last 10s; v29 eases the push-in back out
to the exact passed end framing over the 10s music tail.

Decoded-frame check (ffmpeg framemd5 over the master video stream):
9240 frames hashed, consecutive-duplicate runs: none.
freezedetect (n=-60dB, d=1s): no freeze >=1s detected.

Frames/states unchanged: build_v29 regenerated all frames-full and
animation-states; md5 comparison vs review-repo-v28: frames-full 30/30
byte-identical, animation-states 90/90 byte-identical. They are therefore
not re-included in this changed-files package and stay as the v28 copies
in the repo. fps affects only motion sampling between states, not the
start/mid/end states themselves.
