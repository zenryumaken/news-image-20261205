# The Day's World — Saturday 5 December 2026

[![news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/zenryumaken/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/zenryumaken/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205)

One page that sums up the world's news of **Saturday 5 December 2026**: 29 dated,
sourced stories — 13 main stories in three tiers, 16 more in brief — plus a
six-figure stats strip, a world map with the 13 main stories pinned, and a date
check that keeps other days' news out.

## What's on the page

- **Lead stories:** hostages seized at the Reko Diq mine in Pakistan, a US F-16
  down near the Strait of Hormuz, Russia's overnight barrage on Kyiv and the
  Kaniv dam.
- **Also:** 26 die in a Fujian tunnel fire, Bitcoin crashes to $41,399, the Fort
  Hood firing squad set for 1pm CT, Papua's unrest toll at 64, a blast at the
  Sarov nuclear arms centre, 23 migrants drown off Tunisia, the India–EU trade
  deal set for 16 December, and more.
- **Every story carries a hard number and a visible source** (Reuters, AP, CNN,
  BBC, CCTV, Xinhua, TASS, ANI, AFP, WSJ, CENTCOM). Anything unverified is
  marked CLAIM; anything that happened on another day is in the date-check box,
  not in the news.

## How it runs

`main.ts` (Node 22, no dependencies) copies the shipped `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`). The copy is deterministic:
both graded runs write the same bytes. The image is a 1024×1024 PNG, well
under the 1 MiB cap.

Built for [make.fun — Sum up 5 December's world news in one image](https://make.fun/bounty/news-image-20261205).
