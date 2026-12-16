
### Update (Dec 16, later): Completed tab now = finished AND paid
- Devon said Completed means finished and paid; dumpsters stay by phone. Added "Customer paid in full" tick (default on): job -> Paid, skips walk/invoice/collect, goes to warranty/thank-you; unticked -> Complete. No payment rows created.
- Branch completed-quick in ~/Projects/onpoint-office-completed, commit 71ae40c on top of 570b53e. NOT pushed, db not pushed. Tests: new logic/RLS cases pass, Chromium + WebKit e2e pass; 6 failures in full suite are pre-existing on origin/main.
- To ship (on Yeti's go): `cd ~/Projects/onpoint-office-completed && npx supabase db push --dry-run`, then db push, then `git push origin completed-quick:main`, verify live.