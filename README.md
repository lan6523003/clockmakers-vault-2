# The Clockmaker's Vault 🕰

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/lan6523003/clockmakers-vault-2/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/lan6523003/clockmakers-vault-2/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

A single-frame escape room in the browser. The clockmaker's vault door has **three locks** — a brass key, a 3-digit keypad (742), and symbol dials — and every clue is hiding in plain sight: a stopped clock, a painting, a heavy rug, a locked drawer. Escape before the 5-minute timer seals the vault.

![Room](screenshots/1-room.jpg)
![Keypad](screenshots/2-keypad.jpg)
![Escaped](screenshots/3-escaped.jpg)

## Play
Open `game/index.html` in any desktop browser. No build, no network, no dependencies.

## How it plays
- **Click** objects to search them; found items go to the inventory bar
- **Lock 1 (key):** small key under the rug → desk drawer → brass key
- **Lock 2 (keypad):** the stopped clock (7:42) shows the 3-digit code
- **Lock 3 (dials):** the painting's verse gives the symbol order (moon, star, sun)
- Wrong code/dials cost 15s; hints cost 30s; score = 1000 + time left × 5 − hints × 100
- `R` restart, `Esc` step back from a lock

## Tech
Vanilla JS, one HTML file. `main.ts` (Node 22) copies `game/` + `screenshots/` to `/output` and writes `dossier.json` via the vendored make.fun library.
