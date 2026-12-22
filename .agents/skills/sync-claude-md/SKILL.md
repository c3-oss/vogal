---
name: sync-claude-md
description: Keep CLAUDE.md aligned when AGENTS.md, shared roles, skills, prompts or native agent definitions change.
---

# Sync CLAUDE.md

Review changes to `AGENTS.md`, `.agents/`, `.codex/agents/` and
`.claude/agents/` for their effect on Claude Code. Update `CLAUDE.md` in
the same change when commands, policies or discovery paths change.

Keep the guide concise and point to shared files for detailed workflows.
Edit role instructions in `.agents/agents/` and keep names and descriptions
aligned in both native definitions. Edit skills in `.agents/skills/` and
preserve the `.claude/skills` symlink.
