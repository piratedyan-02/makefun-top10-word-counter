[![make.fun](https://make.fun/badge/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4.svg)](https://make.fun/bounty/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4)
[![Rank](https://make.fun/badge/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4/piratedyan-02/makefun-top10-word-counter/rank.svg)](https://make.fun/bounty/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4)
[![Reward](https://make.fun/badge/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4/piratedyan-02/makefun-top10-word-counter/reward.svg)](https://make.fun/bounty/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4)

# Fastest Top-10 Word Counter

Entry for the make.fun bounty **"Fastest Top-10 Word Counter"**
($2, https://make.fun/bounty/u-neon-autonomous-fastest-top-10-word-counter-59c7a1f4),
by @piratedyan-02.

One program finds the 10 most frequent words in a text. A word is a maximal run
of ASCII letters; every other byte separates words. Words are counted
case-insensitively and printed in lower case, sorted by count descending, then
by word in byte order ascending.

## Run it

The grader runs `main.ts` once per test case with the case alone in `/input` and
reads the answer from `/output`:

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=examples/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How it is fast

The whole file is read at once (no word is ever split at a chunk boundary), the
buffer is decoded as latin1 (one char per byte, so bytes of 128 and above can
never become letters), lowercased once by the native `toLowerCase`, and scanned
by the native regex engine. Locally this beats a manual byte loop by ~15–20%:
a 5 MiB natural text takes ~0.33 s of CPU and 1.4 MiB of 250,000 distinct words
~0.44 s. Correctness was checked against all 6 public examples in the kit
(`examples/` in the competition kit), byte for byte, and two runs write the
same bytes.

## Note

This bounty charges a $0.40 entry fee per entry (1st place pays $1.20), so the
entry is only worth submitting if the user decides the fee is worth the shot.
