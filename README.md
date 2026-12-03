# The World in One Day — 3 December 2026

[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![Rank](https://make.fun/badge/news-image-20261203/Akhmad045/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![Reward](https://make.fun/badge/news-image-20261203/Akhmad045/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203)

**49 dated stories · 40 regions · every story sourced** — Thursday, 3 December 2026,
summed up in one newspaper front page.

## What it is

A single 1024×1024 image that a careful picture editor could judge on its own,
with no news feed:

- **Three drawn lead scenes** — Russian strikes on Kyiv (17 killed, German
  embassy and National Opera hit), Kim Jong Un ending his first state visit to
  China after tea talks with Xi Jinping, and oil topping $95 as the IRGC says
  two more tankers hit mines off the Strait of Hormuz.
- **A world map** with 12 numbered dots matching the stories below it.
- **A UTC timeline** of the day so far (to 01:30 UTC).
- **46 more dated, sourced stories** across Europe, the Middle East, Africa,
  Asia-Pacific, the Americas, and Markets · Sport · Science — each with its
  source, date, and region.
- **By the numbers** panel and a date check: stories were verified 00:40–01:30
  UTC on 3 December 2026; late-2-December items are included only as reported
  in the 3 December (IST) Reuters world news summary, and the page says so.

## How it was made

`draw.py` renders the front page with Pillow (DejaVu fonts, no randomness, no
network, no timestamps), so the output is byte-identical on every run.
`main.py` (stdlib only) copies the pre-rendered `entry.png` to
`/output/entry.png` and validates its PNG magic, size (≤1 MiB), dimensions
(1024×1024), and sha256.

## Files

- `main.py` — entrypoint; writes `/output/entry.png`
- `draw.py` — the renderer (re-run it to regenerate `entry.png`)
- `entry.png` — the front page, 1024×1024

Referral code: `4g7knchf`

[Bounty on make.fun](https://make.fun/bounty/news-image-20261203)
