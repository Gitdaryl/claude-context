## Session: Dec 2-3 2026 (ET)
**Environment:** Antigravity IDE

**What was done:**
- Answered the legal question for a private game: recreating a real 1800s open-air museum village is fine for private play (old architecture is public domain); the museum's name, logo, photos and map art are theirs, so none are used. A renamed version is the default.
- Built a new standalone browser game, Heritage Village, in ~/Heritage-Village (Three.js, no build step, port 8767). It does not touch the two other browser games.
- Layout read off a visitor map by eye: 94 buildings in 7 districts, roads, a rail loop, a lagoon with an island, a creek with a covered bridge, a reenactment meadow and a base ball park.
- Core written first (renderer, camera, player, clock, HUD, minimap, save, plug-in hooks), then six parallel builders, each owning separate files: interiors, props and farm animals, villagers and visitors with period costumes, vehicles and rides, shows, activities.
- Content: 5 walk-in buildings, 48 villagers on day routines, visitors, drivable touring car, high-wheel bikes, steam train, carriage, riverboat, carousel, Civil War skirmish (Blue and Grey companies, no battle flag), vintage base ball, cafes, craft mini-games, bandstand concerts, bells.
- Review found and fixed: hidden-from-above ground plane, invisible roads from above, a const bug that crashed every box collision, buildings on roads/rail/water, doors inside other buildings, show times overrunning closing, spawn facing away from the village, an unbounded cache.

**What's live / deployed:**
- Nothing pushed or deployed. Local only.

**Next up:**
- Playtest by the user, audio checked by ear (no one has heard any sound yet; headless tests are muted).
- Choose a public village name.
- Browser vs Roblox decision (same as the other browser game).
- Round 2: December Holiday Nights mode, more enterable buildings, period music, polish.

**Notes for other environments:**
- Play: double-click ~/Heritage-Village/play.command. Real place names: add ?names=real to the address (remembered).
- Rules, ownership table and interfaces for anyone extending it: ~/Heritage-Village/AGENTS.md and js/ctx.js. Tests: ~/Heritage-Village/tools/tests (run with NODE_PATH pointing at a playwright-core install).
- Notion: Master Task Board row 'Heritage Village game' (Waiting on playtest) and a Session Brain row were filed.