# The 2027 Chaos Forecast Open

[![make.fun · u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b](https://make.fun/badge/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b.svg)](https://make.fun/bounty/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b)
[![rank](https://make.fun/badge/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/badboy0771/chaos-forecast-2027/rank.svg)](https://make.fun/bounty/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b)
[![reward](https://make.fun/badge/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/badboy0771/chaos-forecast-2027/reward.svg)](https://make.fun/bounty/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b)

One line, 130 characters, forecasting how chaotic the 2027 economic crisis gets — as a scene you can photograph, a price you can quote, and a sentence people will actually say out loud.

## The entry

> March 2027: the egg line wraps the block, a dozen costs $11.40, and a woman laughs — 'Same paycheck, half a cart. Who eats first?'

Why this line:

- **One scene** — the egg line wrapping the block. The whole crisis happens in one queue: ordinary errands turning into a crowd.
- **One number** — $11.40 for a dozen eggs. A price tag is quotable on a headline and checkable at the shelf; "prices soar" is neither.
- **One voice** — a woman in the queue laughing at the math instead of crying about it. Gallows humour survives retelling; punditry doesn't.
- **A dated forecast** — "March 2027" opens the line, so the prediction is falsifiable the way a real forecast should be.

## Run it

```sh
node main.ts
```

Writes the single line to `/output/entry.txt` (no trailing newline, so the file's character count equals the line's: 130 of the 140 maximum). For local testing without touching the shared `/output`, set `CHAOS_OUTPUT_DIR` to a scratch directory:

```sh
CHAOS_OUTPUT_DIR=/tmp/chaos-forecast-output node main.ts
```

The program validates the line before writing (1–140 characters, not whitespace only) and fails loudly instead of shipping a line the judge would score 0.
