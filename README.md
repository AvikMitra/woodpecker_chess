# Woodpecker Chess

A web app for training chess tactics by the Woodpecker method.

In the Woodpecker method, one fixed set of tactical puzzles is solved in repeated cycles. The set stays the same from cycle to cycle, and the time needed to solve all of it is expected to roughly halve with each pass, until the patterns are recognised on sight. The app keeps each set frozen and times and records every cycle, so the progress from one pass to the next can be seen.

**Use it:** [avikmitra.github.io/woodpecker_chess](https://avikmitra.github.io/woodpecker_chess/)

## Features

- Puzzle sets imported from the [Lichess puzzle database](https://database.lichess.org/#puzzles) (the decompressed CSV file), filtered by rating
- Puzzle sets imported from a scanned book, one set per chapter
- Every cycle timed and stored, with the time for each pass kept for comparison
- Installs on an iPhone home screen, opens full screen and works offline
- Progress saved on the device after every puzzle

## Running your own copy

The app is a static web page with no server. Any static host works; [INSTALL.md](INSTALL.md) gives step-by-step instructions for GitHub Pages and for adding the app to an iPhone home screen.

## Licence

MIT. See [LICENSE](LICENSE).
