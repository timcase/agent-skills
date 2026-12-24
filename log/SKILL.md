---
name: log
description: Log this chat session's work to Taskwarrior, completing
  matching tasks before creating new ones.
argument-hint: "[project]"
disable-model-invocation: true
---

Record what was done in this chat session in Taskwarrior.

Project: "$ARGUMENTS"

1. List the distinct pieces of work done in this session. Skip any already
   recorded from it (look for annotations containing
   ${CLAUDE_SESSION_ID}).
2. Export the pending tasks with `task status:pending export`, filtered by
   `project:` when a project is given above.
3. Compare each piece of work with those tasks, reading descriptions and
   annotations:
   - **Clear match, fully done:** mark it done, set `end` to when the work
     finished, and add the three annotations from CLAUDE.md.
   - **Partly done:** leave it pending, annotate it with what was done and
     what remains, then add the three annotations from CLAUDE.md.
   - **Unsure:** ask me before changing it.
   - **No match:** create a completed task, following CLAUDE.md. Use the
     project above, or none if it is empty.
4. Report what was completed, annotated and created, with UUIDs.
