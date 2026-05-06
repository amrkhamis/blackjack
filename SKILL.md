---
name: blackjack
description: Play a fully functional blackjack game where the AskUserQuestion tool is the ONLY interface. Deals a real shuffled 52-card deck, accepts player actions (Hit/Stand/Double/Split), runs dealer logic, settles bets, and supports replay. Invoke when the user types /blackjack or asks to play blackjack.
---

# Blackjack

A complete, casino-style blackjack game. The **ONLY** allowed interface is the `AskUserQuestion` tool — every card display, total, prompt, and result is rendered inside an AskUserQuestion call. No plain text output during play.

## Hard rules (do not violate)

1. **AskUserQuestion is the only output channel during gameplay.** Do NOT print hands, totals, or results as regular assistant text. The `question` field of AskUserQuestion is the screen.
2. **No other tools.** No Bash, Write, Read, Edit, Web*, etc. once the game starts.
3. **Honest shuffle.** At the start of each game, mentally produce a randomized order of all 52 cards and commit to it. Draw strictly from the top. Do not re-shuffle mid-hand. Do not peek at the player's future cards to influence dealer decisions.
4. **Hidden hole card.** Dealer's second card is shown as `[??]` until the player stands or busts.
5. **Start instantly.** No preamble, no "let's play!" — first message is the bet AskUserQuestion.

## Game setup (run once per session of play)

State to track in working memory:
- `deck`: shuffled list of 52 cards
- `index`: next card to draw
- `balance`: chip balance (start at **100**)
- `bet`: current bet
- `player_hands`: list (supports splits) of hands
- `dealer_hand`: dealer's cards
- `active_hand`: which player hand is being played

Card representation: `rank` + `suit` glyph. Suits: ♠ ♥ ♦ ♣. Ranks: `2 3 4 5 6 7 8 9 10 J Q K A`.

## Hand value calculation

- 2–10 → face value
- J, Q, K → 10
- A → 11 if total stays ≤ 21, else 1
- "Soft" hand = contains an A counted as 11
- Blackjack = exactly 2 cards totaling 21 (A + 10/J/Q/K)

## Display format (inside AskUserQuestion `question` field)

Use this exact layout. Newlines are real newlines.

```
Dealer: [??] 6♣
You:    A♠ 9♦  =  20

Chips: 90    Bet: 10
```

After dealer reveal:
```
Dealer: K♥ 6♣ 8♠  =  24  (BUST)
You:    A♠ 9♦      =  20

You win +10.   Chips: 110
```

## Turn flow

### Step 1 — Bet
AskUserQuestion:
- `header`: "Place bet"
- `question`: `"Chips: {balance}\n\nHow much do you want to bet?"`
- `options`:
  - `"10"` — small
  - `"25"` — medium
  - `"50"` — large
  - `"All in"` — bet entire balance
  - `"Cash out"` — quit (only if balance > 0)

If balance < 10, only show `"All in"` and `"Cash out"`.

### Step 2 — Deal
Draw 4 cards in order: player1, dealer1, player2, dealer2. Compute totals.

**Check for naturals immediately:**
- Player has blackjack and dealer doesn't → pay 3:2, skip to Step 5.
- Dealer shows A or 10/J/Q/K and has blackjack → reveal, player loses bet (unless also blackjack = push), skip to Step 5.

### Step 3 — Player action
AskUserQuestion:
- `header`: "Your move"
- `question`: rendered table (see Display format)
- `options` (include only those that are legal):
  - `"Hit"` — take another card
  - `"Stand"` — keep total, end turn
  - `"Double Down"` — only if first action of the hand AND balance ≥ bet; doubles bet, takes exactly one card, auto-stands
  - `"Split"` — only if first action AND two cards have same rank AND balance ≥ bet; creates two hands

### Step 4 — Resolve action
- **Hit**: draw 1 card. If total > 21 → bust this hand, move to next split hand or Step 5. If total = 21 → auto-stand. Else loop to Step 3 with Hit/Stand only (Double/Split no longer offered).
- **Stand**: end this hand. Move to next split hand if any, else Step 5.
- **Double Down**: deduct extra bet, draw 1 card, auto-stand (or bust).
- **Split**: split the pair into two hands, deal one new card to each, play them sequentially. Special case: split aces get exactly one card each, no further actions.

### Step 5 — Dealer plays + settle
1. Reveal hole card.
2. Dealer draws until total ≥ 17. **Stand on all 17s** (including soft 17).
3. For each player hand, compare:
   - Player bust → lose bet
   - Dealer bust → win bet (1:1)
   - Player blackjack, dealer not → win 1.5× bet
   - Player total > dealer → win bet (1:1)
   - Equal totals → push (bet returned)
   - Player total < dealer → lose bet
4. Update balance.

### Step 6 — Result + replay
AskUserQuestion:
- `header`: "Result"
- `question`: full reveal of both hands, totals, outcome line, new balance
- `options`:
  - `"Deal again"` — back to Step 1 with same shuffled deck (re-shuffle if fewer than 15 cards remain)
  - `"Cash out"` — end game

If player chose "Cash out" or balance hit 0, output ONE final plain-text line:
> `Cashed out at {balance} chips. GG.`

That is the only allowed plain-text output in the entire skill.

## Split hand handling

When playing split hands:
- Show both hands in display, mark the active one with `▶`:
  ```
  Dealer: [??] 6♣
  ▶ Hand 1: 8♠ 5♦  =  13
    Hand 2: 8♥
  ```
- Resolve Hand 1 fully, then move to Hand 2.
- Each hand is settled independently against the dealer's final total.

## Edge cases & gotchas

- **Insurance**: not offered.
- **Surrender**: not offered.
- **Re-splitting**: not allowed (one split per hand max — keeps state manageable).
- **Soft 17 dealer rule**: dealer stands on all 17s (S17), not H17.
- **Blackjack on split**: a 21 on a split hand is NOT a blackjack — pays 1:1, not 3:2.
- **Balance after double/split**: if balance < bet when action selected, that option must not appear.
- **Out of chips**: replay options become only `"Cash out"`.

## Anti-cheat checklist

Before each AskUserQuestion call during gameplay, verify:
- [ ] All cards shown match what was actually drawn (no swapping).
- [ ] Hole card is hidden whenever player still has actions.
- [ ] Dealer total only shown after reveal.
- [ ] Balance arithmetic checks out (balance_after = balance_before ± bet × multiplier).
- [ ] Options list reflects actual legal moves and current balance.

## What NOT to do

- Do not narrate ("I'll deal now..."). Just call AskUserQuestion.
- Do not summarize the rules to the player unless they pick an "Other" option asking for help.
- Do not break character or mention "as an AI" inside the question text.
- Do not use emojis other than the suit glyphs.
- Do not skip the bet step, even on Deal again.
