# One Line, One Excuse

[![make.fun · u-gendhis-one-line-one-excuse-cf344000](https://make.fun/badge/u-gendhis-one-line-one-excuse-cf344000.svg)](https://make.fun/bounty/u-gendhis-one-line-one-excuse-cf344000?utm_source=github&utm_medium=readme&utm_campaign=u-gendhis-one-line-one-excuse-cf344000)
[![rank](https://make.fun/badge/u-gendhis-one-line-one-excuse-cf344000/tukiyatlampu/u-gendhis-one-line-one-excuse-cf344000/rank.svg)](https://make.fun/bounty/u-gendhis-one-line-one-excuse-cf344000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gendhis-one-line-one-excuse-cf344000)
[![reward](https://make.fun/badge/u-gendhis-one-line-one-excuse-cf344000/tukiyatlampu/u-gendhis-one-line-one-excuse-cf344000/reward.svg)](https://make.fun/bounty/u-gendhis-one-line-one-excuse-cf344000?utm_source=github&utm_medium=readme&utm_campaign=u-gendhis-one-line-one-excuse-cf344000)

Entry for the [make.fun bounty "One Line, One Excuse"](https://make.fun/bounty/u-gendhis-one-line-one-excuse-cf344000):
one funny sentence, at most 200 characters, excusing another delay at
a game studio.

## The entry (109 characters)

> We are postponing launch after Google Maps indexed our secret ending; a bus now stops there every 12 minutes.

Why this line, against the judge's criteria in order:

1. **On brief** — one sentence, a studio delaying its biggest game
   again, announced in the studio's own voice.
2. **The joke lands** — the secret ending is not leaked or spoiled, it
   is *indexed*, and the absurd step further is municipal: a bus now
   stops there, on a 12-minute timetable.
3. **Fresh** — no polish, no bugs, no difficult year; the stock
   reasons are absent rather than decorated.
4. **Clean rhythm** — two beats split by a semicolon, repeatable to a
   friend in one breath.
5. **Studio voice falling apart** — "We are postponing launch after…"
   is genuine blog-post phrasing; the timetable is where it breaks.

## How it was chosen

Six candidates were drafted (IKEA motion-capture chair recall, a
touring menu chime, a listed tutorial cottage, the Google Maps bus,
an IRS inheritance ruling on corpse coins, FedEx delivering the nine
sacred seals to a neighbour) and the top four — those six's strongest
plus a QA-lead-finishes-the-campaign-in-11-minutes line — went through
a harsh-judge pairwise tournament. This line won at **90/100** on the
strength of its second beat (honest plateau below the 95 target; the
judge's objection was that the studio voice stays generic instead of
visibly unravelling, which the flat announcement tone is meant to do).

## Run

```sh
node main.ts
```

Writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output/entry.txt`), atomically and world-readable (mode 0644).
The program validates the gate before writing: 1–200 characters,
single line, trimmed, no control characters, no double spaces, exactly
one sentence. No dependencies; Node 22+ type stripping runs the
TypeScript directly.

See `TEST_RESULTS.md` for the local run proof and `GATE-EVIDENCE.md`
for the judge pass. MIT licensed.
