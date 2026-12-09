# STATE: Santa's Control Room

## Now (2026-12-09, 17:00)
- Live at https://console.bassam.cz (Cloudflare Workers static assets), closing QR page at https://console.bassam.cz/links. Repo github.com/bassamcz/santa-control-room (public), branch `main`.
- Built for the Grok Build Prague hackathon, pitch 2026-12-09 17:00.
- Look: the dashboard lives inside a decorated 1980s control-room rack photo (`assets/rack-wide.jpg`, 16:9, made in Google Flow with Nano Banana). Cams on 4 monitors, Gifts/h and Alerts/min on 2 monitors, throughput on the wide scope, event log on the tall CRT, 6 services on the strips and small screens. Live VU needles drawn over the blank meter faces. VT323 pixel font on all screens.
- Controls are keys only: `C` alert storm, `F` resolve, `Esc` or the X closes the incident card, `P` paste alerts. No buttons, clock or status line on screen.
- GitHub README opens with `docs/demo.gif` (16 s recording of the live site: calm, storm, card, resolve) and describes the rack, the 6 services and the keys. It says it was built at the Grok Build hackathon in Prague, and that it is a working demo: Santa is only the theme, connect your own data and swap the videos and visuals. Links page has 3 QR codes: bassam.cz, console.bassam.cz, the GitHub repo.
- Pitch script: `pitch/DEMO.md` (on-call story, then dashboard, then alarm, then QR page). Offline fallback: `pitch/slides.html` and `pitch/links.html`.

## In progress
- Nothing. Pitch is next.

## Decisions
- 2026-12-09: rack photo layout over the flat glass UI, because Bassam wanted the retro control-room look. Slots are percentages of the 2720x1530 photo (see the `wide rack` CSS block in `index.html`).
- 2026-12-09: VU needles removed from the photo in Flow and redrawn live in SVG so they move with gifts/h, alerts and load.
- 2026-12-09: promo video dropped; live demo plus slides instead.
- 2026-12-09: repo made public; links page has a GitHub QR. Pitch videos purged from history; pitch/video deleted in a normal commit (its CLAUDE.md and AGENTS.md still exist in older commits).
- 2026-12-09: README screenshots retaken from the live site; GIF built from Playwright screenshots (Playwright video needs an ffmpeg download, skipped).
- 2026-12-09: office calm cam reverted to the 45da5aa loop.
- Branch `dashboard-ideas` (X-inspired KPI and card changes) not merged; only the progress line went to main.

## Next
- After the pitch: Better Stack connector plus AI incident card via a Cloudflare Worker.

## Verify
- Local: `python3 -m http.server 8765` in the repo, open http://127.0.0.1:8765, press C then F.
- Deploy: copy `index.html`, `pitch/links.html` and `assets/*` into a `public/` folder next to a wrangler config, then `npx wrangler deploy` (the scratch deploy folder lives in the session scratchpad and is not in the repo).
- Live checks: `curl -sI https://console.bassam.cz/links` and `/assets/rack-wide.jpg` return 200.

## Parked
- True wide layout for mobile; text in the small screens is small on phones.
- Stockings in the photo sit partly under the first service strip.
