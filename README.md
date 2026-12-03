# makefun-word-game

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/mrpouderkarapuz832-cloud/makefun-word-game/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/mrpouderkarapuz832-cloud/makefun-word-game/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

**Chainwords — every word links to the last.** A tiny, complete, playable word game. One self-contained HTML file (`game/index.html`): no network, no install, no account.

## The game

A 5×5 grid of letters, Boggle-style. Tap letters that touch — including diagonally — to spell a word of 3+ letters. Submit a real English word and its letters vanish; fresh letters drop in from above.

**The twist — the chain:** after your first word, every new word must **start with the last letter of the word you just played**. The tiles carrying that letter glow blue. Each linked word grows your chain — and your score multiplier (+20% per link, up to ×3).

Example chain: PLAY → **Y**ARN → **N**EST → **T**IGER → **R**AIN … one letter hands the baton to the next word.

## Rules

- Words must be 3+ letters, each tile used at most once per word.
- Only real English words count (a built-in dictionary of ~1,650 common stems, plus plural / -ed / -ing / -er / -est / -ly / -ies forms).
- A word that doesn't start with the required letter can't be submitted.
- You have **2 minutes**. Stuck with no word starting on the needed letter? **Shuffle** (3 per game) re-rolls the board — your chain survives.

## Scoring

| | points |
|---|---|
| 3 letters | 15 |
| 4 letters | 25 |
| 5 letters | 40 |
| 6 letters | 60 |
| 7 letters | 85 |
| 8+ letters | 110 |
| Rare letters J / Q / X / Z | +8 each |
| Chain bonus | +20% per link, up to ×3 |

## Controls

- **Mouse / touch:** tap adjacent tiles to spell, tap the last tile again to undo it. Buttons: Submit word · Clear · Shuffle · Sound on/off.
- **Keyboard:** `Enter` submit · `Backspace` undo a letter · `Esc` clear.
- Live feedback: the word preview turns green when it's a valid word, amber when it breaks the chain rule, red when it's not in the dictionary.
- Personal best is saved in the browser (localStorage).

Verified 2026-12-03: rendered in a real browser with no console errors; 43 automated playthrough tests passed in Node (dictionary, scoring, adjacency, chain rule, wrong-start rejection, timer/end flow).

## Run it

```sh
node serve.ts
```

then open http://localhost:8080 — or just open `game/index.html` in any browser; it works fully offline. (`node main.ts` hands the game in: it copies `game/` and `screenshots/` to the output directory and writes `dossier.json` for the judge.)

---

<sub>Entered on [make.fun](https://make.fun/?ref=m447nws6&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards</sub>
