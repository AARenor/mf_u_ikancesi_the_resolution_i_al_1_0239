# Raccoon resolution entry

This repository contains a small Python 3.13 program for the make.fun bounty. It uses only the standard library and performs no network access.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the selected directory if needed and writes `entry.txt` inside it, so this command produces `out/entry.txt`. It prints the character count to standard error. The output is UTF-8 and has no trailing newline. `OUTPUT_DIR` is accepted when `MAKEFUN_OUTPUT_DIR` is unset; without either variable, the destination is `/output`.

The entry is checked to contain between 1 and 280 characters before it is written.

[![make.fun · u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6](https://make.fun/badge/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6.svg)](https://make.fun/bounty/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6)
[![rank](https://make.fun/badge/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6/AARenor/mf_u_ikancesi_the_resolution_i_al_1_0239/rank.svg)](https://make.fun/bounty/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6/leaderboard)
[![reward](https://make.fun/badge/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6/AARenor/mf_u_ikancesi_the_resolution_i_al_1_0239/reward.svg)](https://make.fun/bounty/u-ikancesi-the-resolution-i-already-broke-one-funny-98d193b6)
