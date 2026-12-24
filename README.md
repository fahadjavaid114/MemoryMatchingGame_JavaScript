# Memory Matching Game

**Live demo:** [https://fahadjavaid114.github.io/MemoryMatchingGame_JavaScript/](https://fahadjavaid114.github.io/MemoryMatchingGame_JavaScript/)

A browser-based memory matching exercise using HTML, CSS and JavaScript. The original jQuery version is preserved in this repository; the standalone `index.html` entry point runs without external dependencies.

## How to play

1. Flip two cards to reveal their symbols.
2. Matching cards remain face-up. An incorrect pair flips back after one second.
3. Find all eight pairs while tracking moves and time.

## Local run setup

Clone the repository (or download its ZIP and open the extracted folder):

```sh
git clone https://github.com/fahadjavaid114/MemoryMatchingGame_JavaScript.git
cd MemoryMatchingGame_JavaScript
```

Open `index.html` in a modern browser. This version uses visual match feedback only, so no audio files or external libraries need to be served. The original project and its two existing sound files remain unchanged in the source repository; the online demo does not publish those assets.

## Technologies

HTML, CSS, JavaScript, DOM events, game-state management and browser timers.

## GitHub Pages deployment

The separate `gh-pages` branch contains only the reviewed standalone website and `.nojekyll`. Update the published copy when the source entry point changes.
