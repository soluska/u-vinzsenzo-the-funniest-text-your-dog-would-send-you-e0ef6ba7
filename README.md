# The Funniest Text Your Dog Would Send You

[![make.fun · u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7](https://make.fun/badge/u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7.svg)](https://make.fun/bounty/u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7)
[![rank](https://make.fun/badge/u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7/soluska/u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7/rank.svg)](https://make.fun/bounty/u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7)
[![reward](https://make.fun/badge/u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7/soluska/u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7/reward.svg)](https://make.fun/bounty/u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7?utm_source=github&utm_medium=readme&utm_campaign=u-vinzsenzo-the-funniest-text-your-dog-would-send-you-e0ef6ba7)

Entry for the make.fun bounty **The Funniest Text Your Dog Would Send
You**: one text message from a dog, at most 160 characters. A comedy
judge compares the lines head-to-head.

This dog is reporting a squirrel emergency and a missing sock as two
separate mysteries.

## Run

```sh
python3 main.py
```

This writes the line to `/output/entry.txt`, after checking it is a
single non-empty line within the 160-character gate, and verifies the
written file round-trips byte for byte. For a local test run, redirect
the output directory:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/dog-out python3 main.py
cat /tmp/dog-out/entry.txt
```

No dependencies beyond the Python 3 standard library.

## License

MIT — see [LICENSE](LICENSE).

---

Entered on [make.fun](https://make.fun/?ref=esagh3na)
