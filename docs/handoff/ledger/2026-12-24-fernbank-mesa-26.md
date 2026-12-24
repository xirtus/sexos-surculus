# Fernbank on the Mesa 26 driver

- NVK archive: `vendor/nvk-lib-763507a0e` (Mesa 26, #1816). Needs the RTX service fix from `claude/rtx-whole-batches`: with #1714 alone the new driver crashes the RTX on Fernbank's first frames (x17 v642, three of three runs).
- x17 v643 with that fix: two runs of 600 frames, no crash. Still camera 26 to 34 ms a frame at the end, GPU 14.6 to 15.1 ms. Swinging camera 35 to 37 ms, steering in the shown picture 1.5 to 2.3 ms old.
- The old driver was measured on another image (v642: 28 to 31 ms still, 41 to 45 ms swinging), so this is not a strict comparison.
- `--env KEY=VALUE` now also sets the C environment. Rust's std keeps its own table on SexOS, so `NVK_DEBUG` never reached Mesa before. Read from the code, not yet tried on the x17.
