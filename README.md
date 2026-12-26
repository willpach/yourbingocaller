# Bingo Caller

A self-contained browser bingo caller. Open `index.html` in any modern browser; no install or server needed.

## Features
- **Caller:** draw, auto-play, undo, repeat and reset, with voice call-outs and a board of called numbers
- **Cards:** generate and print unique bingo cards
- **Vocabulary Sets:** custom term lists (e.g. language-learning bingo) with optional recorded audio, plus JSON import and export
- **Patterns:** a library of winning patterns, a pattern designer and multi-game progressions

## NDN Bingo Caller
`ndn/index.html` (live: https://ndnbingocaller.pages.dev/ and https://willpach.github.io/yourbingocaller/ndn/) is a community version for Native communities: red, orange and yellow stepped design, "NDN Favorites" patterns (Stepped Mesa, Staircase, Arrowhead, Cloud Steps), Combo and Progressive game shortcuts, and auto-play that waits for each call to finish. Numbers are called with the device's built-in voice; no sound bites. Pick a holiday look from the Theme menu (NDN Classic, Christmas, New Year's, Valentine's, Spring & Easter, 4th of July, Halloween, Fall Harvest); the choice is remembered on that device. Themes are defined in the `THEMES` block near the top of the page. Visits and basic use (games started, themes picked, cards made or printed) are counted with GoatCounter, as `/ndnbingo/` and `ndnbingo/...`; no cookies or names.

## Recording your own numbers
Open `record.html` (on the live site: https://willpach.github.io/yourbingocaller/record.html) to record numbers 1–75 one at a time. It shows the number you're on, saves each clip on the device as you go, and downloads a zip of `1.wav` … `75.wav` that the caller's "Auto-match audio files by name" button picks up.
