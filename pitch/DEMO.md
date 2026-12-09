# Live demo: Santa's Control Room (3 minutes)

Before you start: open https://console.bassam.cz in full screen (Cmd+Ctrl+F), wait until all 4 cams move, then click the page once so the keys reach it. Have `pitch/santa-control-room-pitch.mp4` open in QuickTime as a backup. Copy an alert log to the clipboard: `pbcopy < pitch/sample-alerts.json` (24 alerts in Alertmanager format, the same set the video uses).

| # | Time | Do | Say |
|---|---|---|---|
| 1 | 0:00 | Nothing. Let the calm workshop run. | "Ever been on call? Your phone goes off. Then 49 more times. And it's all one broken thing." |
| 2 | 0:20 | Point at the cams, then KPIs, chart, log. | "This is Santa's workshop tonight. Four cams, gifts per hour, throughput, every service, the live log. All green." |
| 3 | 0:40 | Press `C`. | "Now I break it. Chaos monkey jams the gift chute." |
| 4 | 0:45 | Point at the alert log filling up. | "Fifty alerts in three seconds. Belt timeout, retry failed, queue too deep. Same problem, fifty times." |
| 5 | 1:00 | Point at the incident card on the right. | "The control room reads all of it and hands me one card. Root cause, who it hurts, what to do, and which service failed first." |
| 6 | 1:25 | Press `P`, paste the clipboard, click Triage. (This closes the chaos incident first.) | "It's not only for elves. This is what Alertmanager's /api/v2/alerts returns. Same result: one incident." |
| 7 | 1:50 | Point at the source list on the card. | "No install, no account. It runs in the browser and the alerts never leave the page." |
| 8 | 2:05 | Press `F`. | "I fix it, the elves calm down, and there's my time to calm." |
| 9 | 2:20 | Stay on the calm screen. | "Next step for a real team: a webhook URL that Alertmanager or PagerDuty posts to, so this happens the moment the storm starts." |
| 10 | 2:40 | Say the URL. | "I'm Bassam, a data analyst in Prague. I build tools like this, and my app S8VR is coming to Mac and iPhone soon. I'm open to data roles and freelance work. Try it at console.bassam.cz." |

Keys: `C` chaos monkey, `P` paste alerts, `F` resolve. If `F` does nothing, click Resolve top right.

## If wifi fails
If the site does not load, play `pitch/santa-control-room-pitch.mp4` (61 s, no sound), then open `pitch/slides.html` on slide 4 for the last 2 minutes. Talk over the video with the same lines: problem at 0:00, product at 0:12, chaos at 0:19, resolve at 0:33, real alerts at 0:40, close at 0:52. If the projector can't play video, open `pitch/slides.html` and use the arrow keys.
