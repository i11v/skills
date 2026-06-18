# skills

Personal [Claude Code](https://claude.com/claude-code) skills, authored here and
symlinked into `~/.claude/skills/`.

## Layout

Each skill is a directory under `skills/` containing a `SKILL.md`:

```
skills/
  explore-repo/
    SKILL.md
```

## Installing a skill

Symlink the skill directory into `~/.claude/skills/`:

```bash
ln -s ~/Developer/skills/skills/<skill-name> ~/.claude/skills/<skill-name>
```

Claude Code discovers skills in `~/.claude/skills/` and follows symlinks, so edits
made here take effect immediately.

## Skills

- **explore-repo** — clone and inspect external repositories in a reusable local
  cache at `~/.local/share/explore-repo`, without cluttering the active workspace.
