# Riftbound hub

Personal Riftbound hub: news, majors, local events (Carrum Downs, Melbourne), meta tiers with card data, deck prep, and rules.

- `index.html` is the whole app. It runs as a static page and keeps saved decks in the browser.
- `data/snapshot.json` is the data behind it, as of the date inside the file. The data is also embedded in `index.html`.
- Refresh by asking Claude to refresh the hub. It reads riftdecks, zero.gg, Riftfound, Piltover Archive, riftbound.gg and X, updates the snapshot and pushes a commit.

Data sources: riftdecks.com, zero.gg, Riftfound (official event locator), Piltover Archive, riftbound.gg, Riot news. The "Ask Claude" button only appears when the page runs inside Claude.
