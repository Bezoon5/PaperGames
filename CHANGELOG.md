# Versions

Each version can still be opened at its own link. If an update breaks something, open the previous version's link and carry on.

The game checks for a new version when it opens, when it comes back to the front, and every few minutes. If there is one, it shows a **New version available · Tap to update** banner on the title and contents pages. The version number and **Check for update** are at the bottom of the title page.

| Version | Date | What changed | Open it |
|---|---|---|---|
| **1.0** (current) | 18 Dec 2026 | First release: title page, contents page, Noughts & Crosses, Hangman, Dots & Boxes, Four in a Row, Battleships. Play the computer (easy/medium/hard), pass and play, or two phones. Tally-mark scores, sound, landscape layout, offline once installed, crayon app icon | [v1.0](https://bezoon5.github.io/PaperGames/versions/v1.0/) |

## Releasing a new version

1. Change `APP_VERSION` and `APP_DATE` near the bottom of `index.html`.
2. Put the same number in `version.json` and in `CACHE` in `sw.js`.
3. Copy `index.html` to `versions/vX.Y/index.html` and change `href="manifest.webmanifest"` and `href="icons/` to start with `../../`.
4. Add a row to the table above.
