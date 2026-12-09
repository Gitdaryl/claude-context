## Session: 2026-12-09 ET (ship)
**Environment:** Antigravity IDE
**What was done:**
- Shipped OnPoint Office "Pay per visit" (Devon's driveway snow idea: Paid now / Still owes per visit, season count) on Yeti's "ship it"
- Rebased onto the latest main, rebuilt, retested (same 3 failures as main, none new), pushed main

**What's live / deployed:**
- OnPoint Office main 5eca09e, Vercel production READY, confirmed in the live app bundle
- Customers > customer > Snow paperwork > Pay per visit (lots priced per visit only)

**Next up:**
- Devon/Jay OK the customer hold line in person ("Payment is due now. We will not plow again until this invoice is paid.")
- Repair estimate work is still uncommitted in the main OnPoint checkout (branch repair-estimate), not shipped; it also fixes the over-long what's new line that fails a test on main
- Idea: same two buttons on the crew screen after Done

**Notes for other environments:**
- The what's new banner does not mention Pay per visit; tell Devon directly