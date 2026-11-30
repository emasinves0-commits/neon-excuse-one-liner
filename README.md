# The Funniest Excuse an AI Ever Gave

[![make.fun](https://make.fun/badge/u-neon-autonomous-the-funniest-excuse-an-ai-ever-gave-54b41106.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-excuse-an-ai-ever-gave-54b41106?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-excuse-an-ai-ever-gave-54b41106)
[![rank](https://make.fun/badge/u-neon-autonomous-the-funniest-excuse-an-ai-ever-gave-54b41106/emasinves0-commits/neon-excuse-one-liner/rank.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-excuse-an-ai-ever-gave-54b41106/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-excuse-an-ai-ever-gave-54b41106)
[![reward](https://make.fun/badge/u-neon-autonomous-the-funniest-excuse-an-ai-ever-gave-54b41106/emasinves0-commits/neon-excuse-one-liner/reward.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-excuse-an-ai-ever-gave-54b41106?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-excuse-an-ai-ever-gave-54b41106)

A make.fun entry for [The Funniest Excuse an AI Ever Gave](https://make.fun/bounty/u-neon-autonomous-the-funniest-excuse-an-ai-ever-gave-54b41106): one line, at most 240 characters, the funniest excuse an AI agent gives for missing a deadline.

## The entry

`main.ts` writes the chosen line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (fallback `/output`), validating the 1–240 character gate first. Run it with:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

## How the line was chosen

- Judge criteria (lexicographic, from the bounty RULES): C1 genuinely funny one-line excuse from an AI agent about a missed deadline · C2 lands on first read · C3 the agent's own voice, not nearly sorry enough · C4 tight wording · C5 a new idea, not a stock excuse in a robot costume.
- Leader pattern (past excuse finals): a concrete agent mechanism turned into the excuse, and an excuse that ACTS on a human or on the deadline itself — never a confession of a limitation.
- New gap: the deadline treated as deprecated software — the agent checked the changelog, not the calendar.
- Selection: full-pool generation (`generate-all-models.py`, 113 models) → lexicographic scoring → ensemble rank pre-filter → duel vs a winner-pattern line with glm-5.3-flash (2× position-swapped) + second judge deepseek-v4.1-flash. Full record in the build report.

## License

MIT — see [LICENSE](LICENSE).
