# Farkle scorekeeper

A free web page that keeps score for Farkle, the dice game. You roll real dice; it does the adding up.

**Use it here: https://kitchentally.github.io/farkle/**

- 2 to 12 players, on one shared phone or computer
- Type each turn's points, or tap the dice you kept and have them counted
- Tracks whose turn it is, last turns and the winner
- Undo a turn, or fix an old score
- Change the house rules in Settings

There's no sign-up, and no ads or tracking. Names and scores stay in your browser.

## Run it on your computer

You need Python 3. In Terminal, from this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## How it's made

The whole app is one file, `index.html`, in plain HTML, CSS and JavaScript. The icon and manifest files let you add it to your phone's home screen. `CLAUDE.md` has the scoring rules and notes on how the code works.

I built this with [Claude](https://claude.com), Anthropic's AI assistant.
