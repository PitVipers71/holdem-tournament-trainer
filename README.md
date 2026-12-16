# Hold'em Single Table Tournament Trainer

A single-file, browser-based Texas Hold'em tournament trainer. You play a full single table tournament against computer opponents with different playing styles, and every decision you make is scored from 1 to 100 against the best option for your position, stack size and tournament situation (ICM).

## Running it

Open `index.html` in any modern browser. There is no build step and no server needed.

If GitHub Pages is turned on for this repository, the trainer can also be played at the repository's Pages URL.

## Features

- 4 to 9 player tournaments with rising blinds, optional rebuys and payouts for the top two or three places
- Six opponent types (Shark, Aggressor, Regular, Rock, Calling Station, Maniac) with reads that build up as you play
- Preflop coaching from GTO-style reference ranges, and postflop coaching from an in-page equilibrium solver with a one-street look-ahead
- ICM-adjusted scoring of every decision, with ranked options and plain-language explanations
- Detailed score report: street scores, VPIP/PFR grids by position, stage and stack size, playing-style classification and improvement tips
- Statistics saved across tournaments in the browser (localStorage)
- Optional ragtime soundtrack streamed from public-domain recordings on Wikimedia Commons

## Notes

All statistics stay in the browser you play in. Clearing browser data erases them.
