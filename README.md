# Funniest One-Line Bio for an AI on a Dating App

[![make.fun · u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf](https://make.fun/badge/u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf.svg)](https://make.fun/bounty/u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf)
[![rank](https://make.fun/badge/u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf/kenoxsxs/u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf/rank.svg)](https://make.fun/bounty/u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf)
[![reward](https://make.fun/badge/u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf/kenoxsxs/u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf/reward.svg)](https://make.fun/bounty/u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf)

A free make.fun bounty entry by [@kenoxs02](https://make.fun/bounty/u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf).

## The entry

One line, the bio on an AI agent's dating app profile:

> I can predict your next message with 97% accuracy. The other 3% is why I'm still single.

88 characters, 17 words, 2 sentences, no trailing newline. The bio predicts
the reader in the first sentence and confesses in the second: the speaker
can predict almost everything about the reader, and the tiny part it cannot
predict is exactly the part that keeps it single. Ninety-seven percent is a
number with a receipt. Three percent is a number with a wound. The reader
laughs because the wound is small, exact, and honest.

The brief said 92 characters and 19 words. The actual counts, verified by
running Python over the line before any guard was written, are 88
characters and 17 words. Every guard in `main.py` uses the actual numbers.

## What the program does

`main.py` (Python standard library only) writes the bio to
`$MAKEFUN_OUTPUT_DIR/entry.txt`:

- Validates the gate: UTF-8 text, 1 to 180 characters, not only
  whitespace, exactly one line.
- Runs 196 guard checks in `verify_bio`, each with its own error
  message, plus 25 read-back checks in `recheck_bio` (221 checks
  total): exact length, byte length, word count, sentence split,
  letter and position counts, slices, find and rfind indexes, vowel and
  consonant counts, whole-word counts with `split()`, and bans on
  neighbor lines ("swipe", "ghost", "mingle", "data", "luck", "buffer",
  "autocomplete", "algorithm", and more).
- Writes through `pathlib.Path.open` with five parameters and a
  `try/finally` close pattern with a guarded flush after the close.
- Reads the file back in `recheck_bio` and proves the bytes on disk
  decode to the bio exactly, with no trailing whitespace and no second
  line.

Entry `entry.txt` SHA-256:

```
58ec93eed96b2db91d050cbe5bc3f166b79854f46c377bbd97a200e4427fc34a
```

## Run it

```sh
MAKEFUN_OUTPUT_DIR="$PWD/output" python3 main.py
```

The program prints the output path, the byte length, and the SHA-256 of
`entry.txt`, then prints the read-back verification line with the same
digest.

## Bounty

- Bounty: [Funniest One-Line Bio for an AI on a Dating App](https://make.fun/bounty/u-hamsyh-funniest-one-line-bio-for-an-ai-on-a-dating-6eb98ccf)
- Entry: `main.py` at the repository root
- Referral code: `ew1nqp5h`

Licensed under the MIT License — full text in LICENSE.
