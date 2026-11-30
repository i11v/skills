---
name: prune-docs
description: Delete unwanted documentation from the current changes. Use this skill after an implementation, when the user asks to prune the documentation that was added.
---

Review the documentation added in the current changes and delete what should not be there.

Documentation should contain only important decisions and information that survives time.

Delete documentation of:

- implementation details
- session-specific observations (e.g., issues with the local setup)
- information that can otherwise be trivially extracted from the implementation (e.g., `package.json` scripts)
