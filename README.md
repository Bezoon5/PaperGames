# Paper Games ✏️

Pencil-and-paper games for one or two phones, drawn on a page of a school exercise book. It's the same hand-drawn style as [Paper Penalties](https://github.com/Bezoon5/Paper-Penalties).

<p align="center">
  <img src="screenshots/cover.png" alt="Notepad cover" width="190">
  <img src="screenshots/players.png" alt="Who's playing?" width="190">
  <img src="screenshots/contents.png" alt="Contents page" width="190">
  <img src="screenshots/hangman.png" alt="Hangman" width="190">
</p>
<p align="center"><img src="screenshots/landscape.png" alt="Four in a Row, sideways" width="420"></p>

## Play

**▶ https://bezoon5.github.io/PaperGames/** (once GitHub Pages is switched on, see below)

The app opens on the front of a spiral notepad. Tap it and the page turns:

1. **Cover:** tap to open. The coloured dots change the cover colour.
2. **Who's playing?** Tick one, then write in the names:
   - **Me v the computer:** one phone, with easy, medium and hard settings.
   - **Two players on one phone:** pass and play.
   - **Two phones:** one phone taps **Host a game** and gets a 4-letter code, then **Share invite** to send a link by message. The link opens Paper Games on the other phone with the code filled in, so they just write their name and tap **Join a game**. They can also open the page and type the code. Both phones need an internet connection to find each other.
3. **Contents:** pick a game. In a two-phone game, either player can pick. Scores are kept with tally marks until you leave.

**Sideways or upright:** every game works both ways. Turn the phone (or tablet) sideways and the board moves to the left, with the scores and buttons beside it.

Tip: in Safari, tap **Share → Add to Home Screen**. The game then gets its own icon (the crayon noughts and crosses) and opens full screen.

## The games

| # | Game | Rules |
|---|---|---|
| 1 | **Noughts & Crosses** | Three in a row wins. Whoever starts takes turns each game. |
| 2 | **Hangman** | One player picks a word or phrase (or taps **Pick one for me** for a word from the built-in lists, with a clue). The other guesses letters. 10 wrong guesses and the drawing is finished. Players swap roles each round. |
| 3 | **Dots & Boxes** | Join two dots. Finish a box and you get another go. Most boxes wins. Choose 3×3, 4×4 or 5×5. |
| 4 | **Four in a Row** | Drop counters in a 7×6 grid. Four in a line (across, down or diagonal) wins. |
| 5 | **Battleships** | 8×8 sea, ships of 4, 3, 3, 2 and 2 squares. Shuffle your fleet, tap Ready, then take turns firing. Sink the whole fleet to win. **Two phones or the computer only**, since one phone would give your fleet away. |

In pass-and-play Hangman, a "pass the phone" page hides the word while it's typed, so nobody peeks.

## Updates

When a new version goes live, a **New version available · Tap to update** banner appears on the cover, Who's playing? and contents pages (never mid-game). The version number and **Check for update** are at the bottom of the cover. Once installed, the game also opens with no signal (the computer and pass-and-play work offline).

Every version can still be opened at its own link: see [CHANGELOG.md](CHANGELOG.md).

## Switching on GitHub Pages (once)

Settings → Pages → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save. After a minute or two, the game is live at the link above.

## How it works

- **One file.** The game is a single `index.html` with no build step, made of HTML, CSS, SVG drawing and JavaScript.
- **Hand-drawn look.** The pencil lines, crayon scribbles and paper grain are SVG drawn in code, so there are no image files. New marks are pencilled in with a short animation.
- **Sound.** Pencil scratches, splashes, booms and fanfares are made live with the Web Audio API. On iPhone it also plays with the silent switch on.
- **Two-phone play:**
  - It connects the same way as Paper Penalties: [PeerJS](https://peerjs.com/) (WebRTC) on GitHub Pages, or Claude's shared-page room when opened as a Claude artifact.
  - The host phone keeps the game and checks every move. The joining phone sends its moves and draws what the host sends back, so the two phones can never disagree.
- **Invite links** look like `…/PaperGames/?join=ABCD`.
- **Testing two phones on one computer:** open `index.html?net=local` in two tabs of the same browser.
