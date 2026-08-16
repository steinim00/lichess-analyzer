# Lichess Game Analyzer

A single self-contained HTML page that analyzes your Lichess bullet/blitz games entirely
client-side — no backend, nothing sent anywhere except to lichess.org itself.

## Live demo
Once GitHub Pages is enabled for this repo (Settings → Pages → Deploy from branch `main` / root),
it'll be live at:

```
https://steinim00.github.io/lichess-analyzer/
```

## What it does
- Fetches your recent games straight from the Lichess API (public, or with an optional personal
  token for private games / higher rate limits — the token never leaves your browser tab).
- Replays each game and evaluates every position with a local Stockfish engine (runs as a Web
  Worker in your browser — nothing is uploaded).
- Scores each game 0–100 using the same win%/accuracy formula Lichess uses for its own accuracy
  stat (an approximation, not an exact match to Lichess's own computer-analysis numbers).
- Shows score trends, errors by game phase, time-pressure impact, your worst-performing openings,
  and a sortable per-game table.
- Because it can't use browser storage, long runs can be saved/resumed via JSON export/import.

## Usage
Just open `index.html` (or the GitHub Pages URL above) in a browser, enter your Lichess username,
tune the engine depth/speed settings, and hit **Start analysis**. Larger game counts and higher
depth take longer but give more accurate results — there's a time estimate shown as you adjust
the sliders.
