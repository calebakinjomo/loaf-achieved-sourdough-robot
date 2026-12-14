# Loaf Achieved: A Flour-Dusted Robot's First Sourdough

[![make.fun](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![Rank](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/calebakinjomo/loaf-achieved-sourdough-robot/rank.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)
[![Reward](https://make.fun/badge/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7/calebakinjomo/loaf-achieved-sourdough-robot/reward.svg)](https://make.fun/bounty/u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7)

An entry for make.fun's "Loaf Achieved: A Flour-Dusted Robot's First Sourdough" bounty.

## The picture

A tiny, earnest kitchen robot who has clearly lost a fight with a bag of
flour. Apron and face dusted white, one glowing eye squinting with pride,
both arms hoisting a hilariously lopsided sourdough loaf that leans like it
might slide right off the board. Warm, inviting kitchen; the robot's hopeful
face and the sagging loaf are the whole joke, readable at a glance.

## Run it

```sh
python3 main.py
```

`main.py` is fully deterministic — no time, no randomness, no network, no
input files. It decodes the embedded image and writes it to
`/output/entry.png` (a 1024x1024 JPEG, 237,485 bytes; the scorer accepts a
whole PNG or JPEG up to 1 MiB). The output file is written world-readable
(mode 0644) so the grader can read it.
