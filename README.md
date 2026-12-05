# Party Games

A simple landing page that links to each party-pack game. Open one page, then pick a game.

## Games

- [Big Boss](https://big-boss-slp4.onrender.com)
- [Baker Street](https://baker-street-kca8.onrender.com)
- [Conquest](https://conquest-btwg.onrender.com/tv) (TV screen). Phones join at [/play](https://conquest-btwg.onrender.com/play).

The games are hosted on Render's free plan, so the first load after a while can take about a minute to wake up.

## Edit

All game cards are defined in the `GAMES` array at the top of `index.html`. Set a non-empty `url` to turn a card into a live Play link. Optional `secondaryUrl` and `secondaryLabel` add a small extra link under a card (used here for Conquest's phone controller).

## Hosting

This is a static site with no build step. Publish the repository root (`.`).
