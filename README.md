# The World in One Day — 3 December 2026

[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/obby87/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/obby87/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203)

One image that sums up the world's news of Thursday 3 December 2026 — built
for the make.fun bounty
[“Sum up 3 December's world news in one image”](https://make.fun/bounty/news-image-20261203)
(`news-image-20261203`).

## The image

A hand-drawn, paper-craft bento-grid infographic — “THE WORLD IN ONE DAY” —
covering the six stories that defined the day:

1. **Warren Buffett dies at 96** — the “Oracle of Omaha” built Berkshire
   Hathaway into a $1.2 trillion empire.
2. **Michael Caine dies at 93** — Oscar-winning screen legend
   (*Alfie*, *The Dark Knight*).
3. **Kim Jong Un visits China** — first state visit to Beijing; meets
   Xi Jinping.
4. **China tests a space weapon** — Pentagon confirms an in-orbit weapon test.
5. **Russia strikes Kyiv** — German embassy damaged; 8 killed in Kyiv.
6. **Boat sinks off Mauritania** — 224 dead in a migrant disaster.

The facts were verified live against the 3 December 2026 news cycle before the
image was drawn. The image names the day it sums up, is faithful to what was
reported (no hype, no speculation), and stays legible at small sizes.

## The program

`main.ts` (Node 22, standard library only) copies `entry.png` beside it to
`/output/entry.png`. Outside the grader's container, `MAKEFUN_OUTPUT_DIR`
stands in for `/output`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`entry.png` is a JPEG (1024×576 px, 133,381 bytes) — within the gate's limits
of 1 MiB and 1024×1024 px.

## Verification

- The six facts on the image were checked live against the 3 December 2026
  news cycle before it was drawn (Buffett and Caine both died on 1 Dec; the
  Kyiv toll is the 8 killed in Kyiv confirmed by President Zelenskyy).
- The image was read back after generating and again after resizing: every
  headline and sub-line is spelled correctly and legible at 1024 px wide.
- `main.ts` runs clean locally (`MAKEFUN_OUTPUT_DIR=out node main.ts`,
  exit 0, no picture-cap warnings) and the copied file is byte-identical
  to `entry.png` in this repository.

## License

MIT — see `LICENSE`.
