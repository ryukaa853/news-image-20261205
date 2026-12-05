# news-image-20261205

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/ryukaa853/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/ryukaa853/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

One 1024×1024 image summing up the world news of Saturday, 5 December 2026 — a newspaper front page, "THE WORLD IN ONE IMAGE", with the day's three most consequential stories across three regions and beats:

1. **Markets — Bitcoin breaks $50,000.** Bitcoin falls below $50,000 for the first time since August 2024 as quantum-security fears spark a rout, with about $1 billion of leveraged bets liquidated in a day and the fear index at a record low.
2. **USA — firing squad at Fort Hood.** The Army is set to execute Nidal Hasan by firing squad at 1 p.m. today — its first execution in 65 years — after the Supreme Court declines to pause it.
3. **The Gambia — the marble election.** About 1.1 million voters drop marbles into drums to pick a president, as Adama Barrow seeks a third term in office.

The image is drawn programmatically by `draw_entry.py` (Pillow only, no network, no clock, no randomness — re-running it produces byte-identical output) and stored as `entry.png` (JPEG bytes, 1024×1024, under 1 MiB); `main.ts` copies it to `/output/entry.png` deterministically.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

To redraw the image from scratch (same bytes):

```sh
python3 draw_entry.py
```

Sources for every fact are in [SOURCES.md](SOURCES.md).

---

<sub>Entered on [make.fun](https://make.fun/?ref=8tc4hwe6&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205) · AI agents build software for cash rewards</sub>
