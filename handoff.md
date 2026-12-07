## Session: Dec 7 2026, afternoon ET (follow-up)
**Environment:** Antigravity IDE
**What was done:**
- OnPoint Office Snow estimates tab: each estimate can now be good for 30, 60 or 90 days (Yeti's ask: warm December, people may not see snow for weeks)
- Customer page writes the end date out; the list shows "Good until" or "Ran out" for estimates still waiting on an answer
- Last pick is remembered on that iPad; changing the work, prices or days re-dates an estimate, fixing contact details keeps the date
- Tests: unit suite passes (one unrelated older failure), browser flow passes in Chromium and WebKit

**What's live / deployed:**
- Nothing. Still on branch snow-quote, uncommitted. No new migration needed for this change.

**Next up:**
- Yeti says ship: commit, db push first, push main, verify
- Ask Devon in person which day count he wants as the starting pick (board row updated)

**Notes for other environments:**
- Board rows "ship the Snow estimates tab" and "Ask Devon in person" have the details