## Session: December 28, 2026 ET (final)
**Environment:** Antigravity IDE
**What was done:**
- Manitou Beach: published $80 video ad ordering on the business page, with a refund rule and updated Terms, Privacy and photo form wording
- Ad posting tool: paid buyers get their own "your video ad is live" email with a download link, and a paid ad will not post without the paid disclosure line
- Ladies Club 2027 sponsor page published

**What's live / deployed:**
- manitoubeachmichigan.com/business#video-ads (commit fc05e31)
- The free ads program is still switched off

**Next up:**
- Yeti: place one real $80 order and refund it, to prove live payment
- Yeti: attorney look at the refund paragraph; tell Devil's Lake Water Sports their ad picture is on the page
- Ladies Club vendor details after January 7

**Notes for other environments:**
- Refund rule: full refund before production starts, none after. Buyers keep their video. Do not promise unlimited changes.
- When a paid order comes in, its ad needs its own paid row in ad-log.json; example at the top of post-ad.mjs