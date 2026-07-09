# 2026 Bluegrass Open

Public results & live-scoring site for the **2026 Bluegrass Open**, hosted on
GitHub Pages. Single self-contained `index.html` — no build step.

- **Results** tab — official two-day combined standings (Saturday + Sunday), sourced
  from the final-results PDF, 140 archers across 42 categories.
- **Live Scoring** tab — pulls live standings from the Eyes On Score API (client-side)
  while an event is running; tap an archer for their arrow-by-arrow scorecard. Between
  events it shows a "no live event" state.

## Hosting (GitHub Pages)
Settings → **Pages** → Build and deployment → **Deploy from a branch** → **main / root**.
Live at `https://mhojnacki979.github.io/bluegrass/`.

## Point the Live tab at a tournament
The live board defaults to the Bluegrass Day 1 EOS id. Override per-URL:
```
?id=<encryptedTournamentId>&name=<Display%20Name>
```
- Day 1 — `?id=aE5JNUhiSDNST1JLMEtEdkZLa2ozUT09&name=2026%20Bluegrass%20Open`
- Day 2 — `?id=WVFFRDFPTktiVktTV2pFVGxiWk56UT09&name=Bluegrass%20Open%20Day%202`

The embedded token is EOS's public read key (same one the eyesonscore.com and
Texas Ringer sites ship client-side). API details: private `eos-api` repo.
