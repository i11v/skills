---
name: repo-explorer
description: Clone and inspect external repositories in a reusable local exploration cache. Use this skill when the user asks to explore, inspect, investigate, compare, or answer questions about a repository that may not already be in the current workspace.
allowed-tools: Bash(mkdir -p ~/.local/share/repo-explorer) Bash(ls -la ~/.local/share/repo-explorer) Bash(git clone *)
---

Use this skill to explore repositories without cluttering the active workspace.

## Repository Cache

Use `~/.local/share/repo-explorer` as the local cache directory for repositories being explored.

## Current Cache Contents

```!
mkdir -p ~/.local/share/repo-explorer
ls -la ~/.local/share/repo-explorer
```

## Flow

1. Review the rendered `Current Cache Contents` section above before deciding what to use.

2. Check whether the target repository is already present in `~/.local/share/repo-explorer`.
   - Prefer a stable directory name based on the repository owner and name, such as `owner__repo`.
   - If the repository is already present, use that local checkout for exploration.

3. If the repository is not present, clone it into `~/.local/share/repo-explorer`, then explore it there.
   - Create `~/.local/share/repo-explorer` first if it does not exist.
   - Clone with a clear destination path, for example:

```bash
mkdir -p ~/.local/share/repo-explorer
git clone <repo-url> ~/.local/share/repo-explorer/<owner>__<repo>
```

After opening the repository, inspect its local instructions and project metadata before making assumptions. Prefer `rg`, `rg --files`, and targeted file reads for exploration.
