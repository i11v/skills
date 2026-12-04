# skills

Personal skills, authored here and symlinked into each agent's skills directory.

## Skills

- [explore-repo](skills/explore-repo) — clone and inspect external repositories in
  a reusable local cache at `~/.local/share/explore-repo`, without cluttering the
  active workspace.
- [fetch-comments](skills/fetch-comments) — fetch the review comments on a pull
  request and assess each one in a numbered list.
- [prune-docs](skills/prune-docs) — after an implementation, delete the unwanted
  documentation from the current changes.

## Installing a skill

Symlink the skill directory into the agent's skills directory, replacing
`<path-to-checkout>` with wherever you cloned this repo. Both agents follow
symlinks, so edits made in the checkout take effect immediately.

Claude Code:

```bash
ln -s <path-to-checkout>/skills/<skill-name> ~/.claude/skills/<skill-name>
```

Codex:

```bash
ln -s <path-to-checkout>/skills/<skill-name> ~/.agents/skills/<skill-name>
```
