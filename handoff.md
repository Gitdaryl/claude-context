
## Session: 2026-12-27 (evening ET)
**Environment:** Antigravity IDE
**What was done:**
- Evaluated two repos named video-to-skill (Lum1104 Python, brenoepics Rust). Both passed the same checks: no telemetry, no secret access, shell-free subprocesses, pinned downloads. Lum1104 reference files and the brenoepics Rust source were grepped, not read in full.
- Installed brenoepics/video-to-skill v0.6.0 for Claude Code only. Confirmed sha256, GitHub build attestation by the release workflow, tag ancestry, and that the installed skill text matches the reviewed source. skills.sh shows a Nov 2 "Critical" label from Gen Agent Trust Hub (2 URLs, explained in the repo's SECURITY.md), a Socket "Warn", a Snyk "Pass".
- Installed yt-dlp via Homebrew; downloaded the pinned whisper + VAD models (573 MB).
- Test run on a 19 s YouTube clip: download, captions, frames, OCR all worked in 14.6 s.

**What's live / deployed:**
- Skill: /Users/darylyoung/.claude/skills/video-to-skill
- Binary + models: /Users/darylyoung/Library/Application Support/video-to-skill
- Lock file: /Users/darylyoung/.agents/.skill-lock.json

**Next up:**
- Yeti pastes a real YouTube link and says analyze: `/video-to-skill <URL> analyze`

**Notes for other environments:**
- IDE only: the extractor runs on this Mac. Cowork/Mobile still need the channel-study transcript route or a file.