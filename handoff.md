## Session: 2026-12-19 ET
**Environment:** Antigravity IDE
**What was done:**
- For a private prospect presentation (details kept local): changed the timeline slide so work starts as soon as the client's materials arrive, with an early first look; rebuilt the two affected narrated slide videos and the joined cut.
- Built a private link page for the narrated presentation: one part at a time, stops after each, keyboard driven, keeps playing if wifi drops, plain slides included. Tested locally in Chrome and the Safari engine. Lock is an unguessable key in the address path (static hosting, no cookie).
- Packed the videos into one zip for offline play on an iPad.

**What's live / deployed:**
- Nothing. The link page is built but not deployed.

**Next up:**
- Yeti: settle the open price and name calls, then run the deploy script in the project's link-site folder (it builds, deploys, checks the live page and prints the link).
- Yeti: try the zip on the real iPad before the meeting.

**Notes for other environments:**
- Prospect details, prices, the key and the link stay on the Mac only. Do not copy them into Notion pages others can see or into this repo.
- Reusable lessons: `vercel inspect` prints its alias list to stderr; a secret-in-path link survives being copied from the address bar, a cookie-gated link does not; never test a guessed hostname with a secret in the URL.