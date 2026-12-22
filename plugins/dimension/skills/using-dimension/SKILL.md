---
name: using-dimension
description: Use when the user asks to find, summarize, create, update or move work in their Dimension project-management workspace (spaces, subspaces, stages, tasks, fields, comments, CSV import and export).
---

# Using Dimension

Dimension is the user's project-management app. This plugin connects to it through its MCP server, and every action runs as the signed-in user with that user's permissions.

1. Call `get_structure` first whenever you do not know the spaces, subspaces, stages or field names. Do not guess ids.
2. Use `search` to find existing tasks before creating new ones, so you do not duplicate work.
3. Prefer small, explicit changes: create or update one task or stage at a time and confirm what changed.
4. Tools can be disabled per workspace and some are read-only. A permission or "disabled" error is final: report it to the user and do not try to work around it.
5. Never ask the user for their password or token. If the connection asks to sign in, tell them to approve access in the browser window.
