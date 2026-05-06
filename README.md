# Blackjack

A Claude skill that plays casino-style blackjack using the `AskUserQuestion` tool as the entire game interface — every card, total, prompt, and result is rendered inside a question card.

## Install

Drop `SKILL.md` into your Claude skills directory (e.g. `~/.claude/skills/blackjack/SKILL.md`).

## Play

In Claude Code (or any client that supports skills), type:

```
/blackjack
```

…or just ask Claude to deal a hand.

## How it works

- Starting balance: **100 chips**
- Honest 52-card shuffle, drawn top-down
- Standard rules: dealer stands on all 17s, blackjack pays 3:2, doubling and splitting allowed
- Hole card stays hidden (`[??]`) until the player stands or busts
- All gameplay flows through `AskUserQuestion` — no plain-text narration

See [`SKILL.md`](./SKILL.md) for the full ruleset, display format, and turn flow.

## Rules at a glance

| Action       | When                                                     |
|--------------|----------------------------------------------------------|
| Hit          | Anytime before busting                                   |
| Stand        | Anytime                                                  |
| Double Down  | First action only, balance ≥ bet, one card then auto-stand |
| Split        | First action only, matching ranks, balance ≥ bet         |

Insurance, surrender, and re-splitting are not offered. Split aces get exactly one card each.
