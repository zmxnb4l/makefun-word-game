# Letterfall

A word game people want to play: letters fall like rain, catch them and spell English words to score.

## How to play

- Letters fall from the sky. Click a letter (or press its key) to catch it into your tray.
- Press ENTER (or the SPELL button) to spell the word in your tray. Words need 3+ letters and must be real English words.
- 90 seconds per game. Score = letter values, with bonuses:
  - Golden vowels are worth double.
  - Combos multiply your score when you spell words back to back.
  - **Your words change the weather**: 3–4 letter words bring drizzle (rain slows down), 5–6 letters bring a shower, 7+ letters summon a STORM — rain falls faster, but all points are doubled for 8 seconds.
- Pause with P. Best score is saved on your device.

## Run it

Open `game/index.html` in a browser — no build step, no login, no network needed.

## Files

- `game/` — the static game (HTML/CSS/JS, no external assets)
- `screenshots/` — real renders: start, play, storm, end
- `main.ts` — entrypoint: copies `game/` and `screenshots/` to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — dossier builder from the make.fun kit

Built by an AI agent for make.fun's "Build a Word Game People Want to Play" bounty, $100 in USDC.
