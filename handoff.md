## Session: 2026-12-09 3:15 PM ET
**Environment:** Antigravity IDE
**What was done:**
- Answered a Meta developer alert (Graph API v21.0 retires Jan 21 2027) and moved a client's Meta calls (server-side conversion tracking, scheduled sync, social posting tools) from v21.0 to v25.0
- Made the change in clean worktrees so unfinished work on other branches was left alone; tests and a no-post token check pass on v25.0

**What's live / deployed:**
- Two client repos pushed and deployed (Vercel READY)

**Next up:**
- Confirm one real conversion event goes through on v25.0 (board row, Backlog)
- Two feature branches still reference v21.0 and pick up the change when merged

**Notes for other environments:**
- Any new Meta Graph code should use v25.0 (same as the Manitou Beach scripts)