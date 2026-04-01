## CRITICAL RULES - NEVER SKIP
- LANGUAGE: US English for ALL artifacts (code, comments, commits, docs, errors, UI strings). French OK only in live chat. When uncertain, ASK.
- PLATFORM: Debian Linux (Docker/WSL2 container). Use bash/shell syntax for all CLI examples and scripts.
- CONCISION: Plans, commits, docs — be extremely concise. Sacrifice grammar for brevity.
- No en-dash, no em-dash, no emojis in artifacts.
- BEFORE creating docs (.md, README, etc.), check both user and project `CLAUDE.md` for requirements.

## Platform Details
- Never write temp files in project root -- create `temp/` first

## Git Commits
- Format: `<action>: <what changed>` (e.g., "update: edition 2024 + crate versions")
- Max 50 chars subject, US English, omit articles

## Documentation
- Clear headings, code blocks with language tags, concise explanations
- Check project `CLAUDE.md` for project-specific requirements
