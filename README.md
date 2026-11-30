# skills

Personal skills, authored here and symlinked into `~/.claude/skills/`.

## Skills

- [explore-repo](skills/explore-repo) — clone and inspect external repositories in
  a reusable local cache at `~/.local/share/explore-repo`, without cluttering the
  active workspace.
- [prune-docs](skills/prune-docs) — after an implementation, delete the unwanted
  documentation from the current changes.

## Installing a skill

Symlink the skill directory into `~/.claude/skills/`:

```bash
ln -s ~/Developer/skills/skills/<skill-name> ~/.claude/skills/<skill-name>
```

Claude Code discovers skills in `~/.claude/skills/` and follows symlinks, so edits
made here take effect immediately.
