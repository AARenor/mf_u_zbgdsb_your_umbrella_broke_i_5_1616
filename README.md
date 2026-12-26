# Umbrella excuse

[![make.fun · u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1)
[![rank](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/AARenor/mf_u_zbgdsb_your_umbrella_broke_i_5_1616/rank.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1/AARenor/mf_u_zbgdsb_your_umbrella_broke_i_5_1616/reward.svg)](https://make.fun/bounty/u-zbgdsb-your-umbrella-broke-in-the-rain-one-sentence-19e775a1)

This small Python 3.13 program writes the bounty entry to `entry.txt` using only the standard library. It does not use the network.

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` selects the output directory. When it is unset, `OUTPUT_DIR` is used; when both are unset, the program uses `/output`. It creates the selected directory if needed and prints the character count to stderr.

For the command above, the result is `out/entry.txt`. The file contains UTF-8 bytes and has no trailing newline or other bytes after the sentence.
