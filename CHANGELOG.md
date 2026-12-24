# Changelog

## 1.1.0 (2026-12-24)

Maintenance release. 18 skills across 7 packs.

### Changed
- Skills that fan out to subagents (`directors`, `dream-team`, `orchestrate`, `miracle-security`, `action-items`) no longer name the old `Task` tool. They describe the action, and say what to do when subagents are not available.
- Capitalised emphasis (`CRITICAL`, `SIMULTANEOUSLY`, `Do NOT`) replaced with plain wording and the reason behind the rule. Current models over-react to shouted instructions.
- `miracle-security`: agent system prompts moved to `references/agent-prompts.md`. `SKILL.md` went from 613 to 279 lines.
- `skill-checkup`: frontmatter `name` now matches the folder, so the command is `/skill-checkup` (was `/checkup`).

### Added
- `.claude-plugin/marketplace.json`: each pack installs as a Claude Code plugin.
- `dream-team` is now installed by `install.sh` with the thinking pack. It was in the repo but the installer skipped it.

### Fixed
- Skill counts in `install.sh` and `ARCHITECTURE.md`.

## 1.0.0 (2026-02-21)

Initial release. 17 skills across 7 packs, battle-tested across 1169+ sessions.

### Memory Pack
- `session-save` - Save session context to project memory
- `search-memory` - Query observations with progressive disclosure
- `memory-health` - Validate memory system integrity
- `memory-init` - First-run setup wizard
- `project-status` - Quick project status from dossier + git
- 3 rules: `session-start`, `session-end`, `auto-observe`

### Thinking Pack
- `directors` - 5-director virtual advisory board
- `frameworks` - 50 frameworks organized by project stage
- `orchestrate` - 2-4 parallel specialized agents
- `miracle-unstuck` - Adaptive deep interview for getting unstuck

### Research Pack
- `researching-web` - Web research with confidence scores
- `triangulate` - 3+ source fact verification
- `learned-lessons` - Knowledge base from solved problems

### Business Pack
- `transcript-to-proposal` - Call transcript to commercial proposal + prototype

### Content Pack
- `action-items` - Extract tasks from transcripts and documents

### Productivity Pack
- `aqal-review` - Weekly integral review across 4 quadrants

### Meta Pack
- `skill-checkup` - Skills library health audit
- `miracle-security` - Security review and enterprise assessment
