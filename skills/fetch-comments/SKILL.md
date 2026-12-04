---
name: fetch-comments
description: Fetch and assess the code review comments on a pull request. Use this skill when the user asks to fetch, check, or assess review comments on a PR.
---

Fetch the review comments on the pull request (the current branch's PR unless the user names another) and assess each one against the current code. Do not change any code; only report.

Cover inline review threads, review bodies, and PR-level comments. Skip resolved threads unless the user asks for them; resolution state is only available through the GraphQL `reviewThreads` field. When one comment makes several separate points, give each point its own entry.

Output one numbered list, numbered continuously, so the user can refer to a comment by its number. Format each entry like this:

````markdown
### 1. <short title>

**@author** · `path/to/file.ts:42` · [link](<comment url>)

> The full comment, verbatim, without bot boilerplate.
>
> **@replier:** any replies in the thread, also in full.

```ts
the few lines the comment points at
```

**Assessment:** Whether the comment is correct, checked against the code, and what to do about it.
````

When a comment is not attached to a line, show the code it is about if you can locate it; otherwise omit the location and the snippet.
