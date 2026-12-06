## Session: 2026-12-05 evening ET
**Environment:** Antigravity IDE
**What was done:**
- Client book print file: the client supplied the correct ISBN for the distributor edition. Updated the copyright page in the PDF/X-1a interior (color and B&W), fixed a name typo on the same page, rebuilt, re-ran all print checks (only the one page changed).
- Drafted the hand-off email (not sent) with a change note for the client.
- Added backlog items for the other edition's copyright page and a cover/trim check.

**What's live / deployed:**
- Nothing deployed or sent. Files are local in the client's archive folder.

**Next up:**
- Yeti uploads the print file to Drive, pastes the link into the Gmail draft, sends.

**Notes for other environments:**
- Pages-exported PDFs embed font subsets: an edit can need glyphs the subset lacks; use another font object already on the page.
- The PDF/X-1a build script is zsh; running it with bash silently drops flags and gs fails at the end with "Permission denied".