# Snack Deck

Small card games that work offline as iPhone home-screen apps.

All decks: **https://jjmmcewan.github.io/snack-deck/decks/**

| Deck | Link |
|---|---|
| Snack Deck (exercise + Watch-Along) | https://jjmmcewan.github.io/snack-deck/ |
| Le jeu des temps | https://jjmmcewan.github.io/snack-deck/temps/ |
| Cache-cache en français | https://jjmmcewan.github.io/snack-deck/cache-cache/ |
| Enquête à l’imparfait | https://jjmmcewan.github.io/snack-deck/enquete/ |
| Cartes avoir / être (printable) | https://jjmmcewan.github.io/snack-deck/avoir-etre/ |
| Les classes de mots, en cartes | https://jjmmcewan.github.io/snack-deck/classes-de-mots/ |
| Le Bescherelle, mode d’emploi | https://jjmmcewan.github.io/snack-deck/bescherelle/ |

On iPhone: open a deck in Safari, tap **Share → Add to Home Screen**, and open it once while online. After that it works offline.

## Files

Each deck has its own folder (the Snack Deck lives at the top level) with:

- `index.html`: the game
- `sw.js`: offline cache (bump `VERSION` whenever `index.html` changes)
- `manifest.json` and `icon-*.png`: home-screen app settings and icons

`decks/` is the list of all decks. `.nojekyll` tells GitHub Pages to publish the files as they are.
