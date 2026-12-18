# Deck Delver

A solo dungeon-crawl card game for your phone, played with a regular 44-card deck.
Black cards are monsters, diamonds are weapons and hearts are health potions.
Face rooms of four cards, pick three, wield weapons that wear down, and try to escape the dungeon alive.

**Play it in your browser:** see the GitHub Pages link in this repository's About section.

## Features

- Built for phones; works on any modern browser (no install, no account).
- Five languages: English, עברית (Hebrew, right-to-left), Français, Español, Italiano.
- A full rules page with interactive examples (deck explorer, fight calculator).
- An optional in-game guide that explains each rule the moment it matters.
- Your game is saved automatically on your device. When you come back you can
  continue where you left off or start from scratch.
- Undo, best score, and "Add to Home Screen" support.

## Privacy

There are no accounts, servers, analytics or cookies. The game keeps its state only in your
own browser (`localStorage`), so each player and each device has its own separate game.
Clearing your browser data resets it.

## Rules

Deck Delver follows the rules of **Scoundrel**, the free solo card game by
Zach Gage and Kurt Bieg (2011). Deck Delver is an independent, unofficial version
with its own art and code. Read the full rules inside the game (Rules button).

One point differs between rule write-ups: whether a weapon can fight a monster *equal*
to its last kill. The game allows ties by default; the rules page has a "strict" setting.

## Run it locally

It's a static site with no build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Files

| File | What it is |
| --- | --- |
| `index.html` | The game, rules page, styles and logic |
| `i18n.js` | All text in the five languages |
| `manifest.webmanifest`, `icon*` | Home-screen app icon and metadata |

## License

Code and art: MIT (see `LICENSE`). The game rules are by Zach Gage and Kurt Bieg.
