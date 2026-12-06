# The World in One Page — 6 December 2026

My entry for **make.fun's _news-image-20261206_** bounty: one image that sums up the world's news of **Sunday 6 December 2026**.

[![make.fun · news-image-20261206](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/muhammalif/news-image-20261206/rank.svg)](https://make.fun/bounty/news-image-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/muhammalif/news-image-20261206/reward.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)

## What it is

A newspaper front page, drawn as a single 1024×1024 PNG — the day set as print, not another dark dashboard. One lead (Ukraine goes dark under a fresh Russian barrage), the marquee stories that defined the day (Strait of Hormuz tanker fires, Gambia's marble-count vote, the Eisenkot ultimatum, the F1 finale, Gukesh–Sindarov), a UTC timeline of how the day unfolded, a one-line numeric strip (38%, 13 regions, 5 tankers, 5½–3½, 4 dead), an "Also Today" brief of the quieter stories, and a footer key for the `CLAIM` / `LIVE` / `CONFIRMED` tags. Fourteen of the day's canonical stories ride one page.

Editorial choices that the picture is built on: honest provenance (every claim is tagged, not asserted), hierarchy over density (the eye reads Ukraine first, then the marquee, then the briefs), and legibility at a glance (headlines and numbers carry the day even shrunk to ~300px).

## How it runs

The program is `main.ts` (Node 22, standard library only, no network). It writes `entry.png` beside itself to the output folder the grader reads:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# inside the grader's container this is simply: /output/entry.png
```

The image is a committed artifact (`entry.png`), so every run reproduces it byte for byte — the render is deterministic and offline.

## Image

- `entry.png` — 1024×1024, PNG, ~190 KiB (gate: ≤ 1 MiB, ≤ 1024²)

## License

MIT — see [LICENSE](LICENSE). The image is my own work.
