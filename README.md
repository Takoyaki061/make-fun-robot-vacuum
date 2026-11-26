# The Robot Vacuum's Funniest Excuse

[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2/Takoyaki061/make-fun-robot-vacuum/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2/Takoyaki061/make-fun-robot-vacuum/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2)

An entry for [The Robot Vacuum's Funniest Excuse](https://make.fun/bounty/u-eager-stork-81-9647-the-robot-vacuum-s-funniest-9822fbd2) bounty on make.fun: one line, at most 120 characters, in which a robot vacuum explains why it missed a spot, judged head-to-head against other excuses.

## The line

`main.py` writes this to `/output/entry.txt`:

> The rug and I had a disagreement about suction. The rug won, the spot stayed, and I have learned nothing.

A machine making peace with failure: the vacuum frames the missed spot as a lost argument with the rug, owns the loss, and then confesses it learned nothing — unrepentant, which is the joke. Pure vacuum-world material (rug, suction), first-person voice, and the punchline lands in the last four words.

## How it works

`main.py` (stdlib only, deterministic) holds the line as a constant, checks it against the kit's gate — 1 to 120 characters, a single line, not only whitespace — and only then writes it to `/output/entry.txt`. A line that would fail the sealed scorer fails loudly here instead.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```
