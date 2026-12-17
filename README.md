# laoshi-stroke-data

Stroke-order data used by the Laoshi iOS app's Write It stage.

## Source and license

Derived from [Make Me a Hanzi](https://github.com/skishore/makemeahanzi), through the
[hanzi-writer-data](https://github.com/chanind/hanzi-writer-data) package (version 2.0.1).

Copyright 1999 Arphic Technology Co., Ltd.; copyright 2016 Shaunak Kishore.
Licensed under the **Arphic Public License** (see `ARPHICPL.TXT`, included unaltered).
You may copy, modify and redistribute this data under that license.

## Changes (14 November 2026; updated 21 November 2026, 15 December 2026 and 17 December 2026)

`laoshi-strokes-v1.json` is a modified version of the source data:

- Only the 1,148 characters taught in Laoshi (Days 1–360, including the HSK 3.0 words added in December 2026, and the starter packs) are included, plus the 431 traditional forms Laoshi shows when a learner picks traditional characters (each character alone and as written in its word, such as 麵 in 麵條): 1,579 characters in all.
- Only stroke medians (centre lines) are kept. Outlines are dropped.
- Coordinates are converted from the 1024-unit font box (y up, baseline 900) to 0..1 with y down, and rounded to 3 decimals.
- Each stroke has a short spoken description added for VoiceOver.

The file is built by `scripts/generate-stroke-data.py` in the Laoshi app repository.
