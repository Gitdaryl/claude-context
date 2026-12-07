
## Session: 2026-12-07 ET
**Environment:** Antigravity IDE
**What was done:**
- Built a measured Blender model of an existing client site for a previz job (photogrammetry camera solve from drone stills, scripted Blender build, matched cameras, six render passes per camera)
- Verified it against the photos, including a hold-out photo; fixed three errors the hold-out caught
- Board: one row closed (existing-site model), one filed (vision pass on that base); Session Brain row added

**What's live / deployed:**
- Nothing deployed. Local project only: ~/Projects/dlyc-previz (README.md has everything)
- Review sheets linked in ~/Previews, dated 2026-12-07

**Next up:**
- Vision pass on the Blender base (waits on the client's design pick)
- Optional: tie the remaining photo sets into the frame; shoot the two missing ground angles

**Notes for other environments:**
- Drone stills carry EXIF DigitalZoomRatio; group frames by zoom before any photogrammetry solve
- In headless Blender 5.2 the view-transform list cannot be read up front; set it with try/except, and use Raw for data passes