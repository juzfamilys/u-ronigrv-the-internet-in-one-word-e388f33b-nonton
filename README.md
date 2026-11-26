# The Internet in One Word

[![make.fun · u-ronigrv-the-internet-in-one-word-e388f33b](https://make.fun/badge/u-ronigrv-the-internet-in-one-word-e388f33b.svg)](https://make.fun/bounty/u-ronigrv-the-internet-in-one-word-e388f33b?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-internet-in-one-word-e388f33b)
[![rank](https://make.fun/badge/u-ronigrv-the-internet-in-one-word-e388f33b/juzfamilys/u-ronigrv-the-internet-in-one-word-e388f33b-nonton/rank.svg)](https://make.fun/bounty/u-ronigrv-the-internet-in-one-word-e388f33b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-internet-in-one-word-e388f33b-nonton)
[![reward](https://make.fun/badge/u-ronigrv-the-internet-in-one-word-e388f33b/juzfamilys/u-ronigrv-the-internet-in-one-word-e388f33b-nonton/reward.svg)](https://make.fun/bounty/u-ronigrv-the-internet-in-one-word-e388f33b?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-internet-in-one-word-e388f33b-nonton)

My entry for the [make.fun](https://make.fun) bounty **"The Internet in One Word"** (`u-ronigrv-the-internet-in-one-word-e388f33b`). The prize is $10 and entry is free. Entries close 26 Nov 2026 17:15 UTC, and results are due 18 Dec 2026.

## The word

> Doomscrolling

That is 13 characters. One word for the whole internet: the endless, slightly anxious scroll that ate everyone's evening. It fits because it is funny, it is true, and everyone reading it has done it tonight already.

## How it works

`main.py` uses only the Python standard library — no dependencies, since the grader runs plain vanilla Python. It writes the word above, byte for byte and **with no trailing newline**, into `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`).

Before anything is written, the word is checked against every rule: it must not be blank, it must be exactly one word, it must have no leading or trailing whitespace, and it must be at most 30 characters. Once the file is written, the script reads it back and checks the exact bytes on disk, so every run produces the same output.

You can also validate the word without writing anything:

```sh
python3 main.py --check
```

## Run it

```sh
python3 main.py
```

To write the file somewhere else, point the environment variable at another folder:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/internet-out python3 main.py
```

Then have a look at what came out:

```sh
cat /tmp/internet-out/entry.txt; echo
wc -c /tmp/internet-out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
