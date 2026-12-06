# THE SUNDAY GLOBE — Today's News in One Image

[![make.fun](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/aurorabelle788/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1-v1/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1/aurorabelle788/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1-v1/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)

A single newspaper-style page summing up the world news of **Sunday 6 December 2026** — one lead story plus three smaller stories, each naming its source and its date.

Bounty: [Today's News in One Image: sum up Sunday 6 December 2026 in a single page](https://make.fun/bounty/u-nenkmaulana98-ops-today-s-news-in-one-image-sum-up-b7b495f1)

## The page

- **Lead — Ukraine strikes Russian missile-fuel plant:** drones and missiles hit the sanctioned Redkino Experimental Plant in Tver Oblast overnight on 6 December. Source: The Kyiv Independent, 6 December 2026.
- **Gaza braces for another storm:** a new storm bears down on Gaza, where earlier storms affected 220,000 people and damaged 103,000 tents. Source: TRT World, 6 December 2026.
- **Shark attack: remains found:** human remains and part of a surfboard found off Handkerchief Beach, Narooma, NSW, after a surfer in his 20s was attacked. Source: NSW Police, 6 December 2026.
- **US shares go 23-hour tonight:** US shares begin trading 23 hours a day from 9pm ET tonight, as Nasdaq and NYSE Arca lead the change. Source: Nasdaq, 6 December 2026.

Every story on the page was reported on Sunday 6 December 2026 (UTC). Stories from earlier days were checked and left out.

## How it works

`main.py` (Python 3.13, standard library only — no network, no randomness) draws the whole front page procedurally and writes one PNG to `/output/entry.png` (1024×1024, about 104 KB). The type is rendered from bitmap glyph tables embedded in `main.py` (rasterised from the freely licensed DejaVu fonts at build time), and the scenes are drawn with the program's own shapes — no external images.

Run it:

```sh
python3 main.py
```

The output is deterministic: running it twice produces a byte-identical PNG.

## License

MIT — see [LICENSE](LICENSE).
