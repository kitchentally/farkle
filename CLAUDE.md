# Farkle scorekeeper

A free web page that keeps score for Farkle, a dice game. Players roll real dice; the app only does the scoring. It is shared by link, with no sign-up, and used by families and friend groups, mostly on phones passed around a table.

## Working with me

- I'm learning. Explain what you're about to do and why, in plain language.
- I use a Mac. Give Mac steps and shortcuts.
- Make small changes, one at a time. Don't refactor or add features I didn't ask for.
- Ask before you push, publish, rename the repo, or change any GitHub setting.
- Tell me when an idea of mine is a bad one.

## Current state

- The whole app is one file, `index.html`: HTML, CSS and plain JavaScript. No framework, build step, dependencies or server.
- The only other site files are for adding it to a phone's home screen: `manifest.webmanifest`, `icon-180.png` (iPhone), `icon-512.png` (Android) and `icon.svg` (the source drawing and browser tab icon). If the drawing changes, export both PNGs again.
- It began as a Claude artifact. That version is still public, and changes here do not update it.
- Live at https://kitchentally.github.io/farkle/, hosted on GitHub Pages from the `kitchentally/farkle` repo.
- **Every push to `main` updates the live site** within a few minutes. Test locally and get my OK before pushing.
- Renaming the organization or the repo breaks the live link. Renaming the organization also loses games saved in people's browsers.

Keep it a single file unless there is a clear reason to split it. If you think there is, make the case first.

## Run it

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## House rules (defaults)

These live in the `NORMAL` object. Don't change a default without asking.

| Rule | Default |
|---|---|
| Players | 2 to 12 |
| Points to win | 10,000 |
| Minimum to get in | 750 in a single turn |
| After someone reaches the goal | Everyone else gets one last turn |
| All 6 dice score | Must roll again |
| Leftover dice | The next player may build on them, if already in |

Every rule except the player limits can be changed in Settings.

### Dice scoring

| Dice kept from one roll | Points |
|---|---|
| Single 1 | 100 |
| Single 5 | 50 |
| Three 1s | 1,000 |
| Three of any other number | Number x 100 |
| Four or more alike | Doubles for each extra die (three 4s = 400, four = 800, five = 1,600) |
| Straight, 1 to 6 | 1,500 |
| Three pairs | 1,500 |

- A setting switches four, five and six alike to a flat 1,000 / 2,000 / 3,000.
- "Three pairs" means every number shows an even count, so four alike plus a pair qualifies.
- The app uses whichever way of counting the dice is worth more.
- Scores must be multiples of 50. A Farkle scores 0.

## How the code works

- `S` is the saved state: players, settings, and `turns`, a flat list of scores in play order.
- `calc()` works out totals, whose turn it is, last turns and the winner from `turns`. **Never store totals separately.** This is what keeps Undo and score fixes correct.
- `S.left` records how many dice each turn left over, for the next player to build on.
- `points()` scores the dice kept from one roll. `tally()` adds up the current turn.
- `draw()` redraws the screen from the state.
- Games save in the browser's `localStorage` under `farkle-score-v1`. If the saved format changes, extend `mig()` so games in progress survive.
- Player names go through `esc()` before being put into HTML. Keep it that way.
- `window.claude?.hot` and the `claude:search` tag only matter inside Claude. They are harmless elsewhere and can be removed for the live site, but `boot()` must still load the saved game.

## Design

- Bold red background with a faint dice pattern, ivory panels, gold for the main action. Colours are CSS variables in `:root`.
- The game must fit one screen without the page scrolling, on a computer and on a phone held upright or sideways.
- Large tap targets, readable across a table.
- Keep keyboard support, screen reader labels and reduced-motion support working.

## Check before calling a change done

1. Play a short game with 2 players, and look at the board with 12.
2. Check phone upright, phone sideways, and desktop sizes.
3. A first score under 750 is refused; 750 is accepted.
4. Reaching 10,000 gives everyone else exactly one more turn, then shows the winner.
5. Undo works, and fixing an old score updates the totals.
6. Both the keypad and "Count dice" work, including building on leftover dice.
7. Refreshing mid-game keeps the game.
8. No errors in the browser console.

## Privacy

- This file and the repo's history are public. Never add real names, emails, or details about me or the players.
- Commits use the brand name, Kitchen Tally, and GitHub's no-reply email, set for this repo only. In a new copy of the repo, check `git config user.name` and `git config user.email` before committing.
- No analytics, trackers, ads, accounts or outside scripts. Scores stay in the player's browser.

## Later, not now

- Working offline
- A custom domain
