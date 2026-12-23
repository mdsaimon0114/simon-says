# Simon Says Game

A classic memory-sequence game built with vanilla HTML, CSS, and JavaScript.

**Live Demo:** https://mdsaimon0114.github.io/simon-says/ *(available after enabling GitHub Pages)*

## What It Does

- Starts a new game when you press any key on the keyboard
- Highlights a random colored tile each round and builds a growing sequence
- Checks every click against the generated sequence in order
- Tracks the current level and keeps the highest score achieved during the session
- Flashes the screen red briefly on game over and resets the board for another round

## How It Is Done

- **HTML (`index.html`):** Displays the game title (`<h1>`), session high score (`<h3>`), status message (`<h2>`), and a 2×2 grid of four clickable colored pads (`red`, `yellow`, `green`, `blue`) grouped inside `.btn-container`.
- **CSS (`style.css`):** Styles the layout with a dark emerald minimal theme (`#06130e` canvas, emerald glass pad container, muted red/amber/emerald/blue tiles, pill high-score badge, and `Space Grotesk`, `Inter`, and `JetBrains Mono` typography) matching [saimon-cse.web.app](https://saimon-cse.web.app). Flash states (`.btn.flash` and `.btn.userFlash`) give visual feedback for game prompts and player clicks, and a media query shrinks the tiles for narrow mobile viewports.
- **JavaScript (`script.js`):**
  - Stores the target and player sequences in `gameSeq` and `userSeq`, alongside `started`, `level`, and `highScore`.
  - Listens for `keypress` on `document` to start the game and calls `lvlUp()`, which clears `userSeq`, increments `level`, picks a random color from `btns`, appends it to `gameSeq`, and flashes that button via `gameFlash()`.
  - Handles tile clicks in `btnPress()`, flashing the clicked tile with `userFlash()`, pushing its `id` to `userSeq`, and validating the move in `checkans()`.
  - On a mismatch, updates `highScore` if beaten, shows the score message, briefly sets the background to red for 500 ms before clearing the inline background style (returning to the CSS dark theme), and calls `reset()`.

## Project Structure

```text
simon-says/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Run Locally

No build step or dependencies are needed.

1. Clone this repository:
   ```bash
   git clone https://github.com/mdsaimon0114/simon-says.git
   ```
2. Open `index.html` in your browser and press any key to play.

## Built With

- HTML5
- CSS3
- Vanilla JavaScript (DOM Events & Timers)

## Author

**Md. Saimon** — [GitHub](https://github.com/mdsaimon0114) · [Portfolio](https://saimon-cse.web.app)
