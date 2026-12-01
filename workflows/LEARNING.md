# Learning Workflow

Use at the end of a task when the user corrected how you work or rejected an approach, a rule was
missing, wrong, or ignored and that cost time, or you found a durable, non-obvious fact the next
session would need. Skip it otherwise. In a retro, also look for a pointer the agent lacked, a
missing automated check, a costly tool call, and stale rules or ones the model follows anyway.

## Filter

Keep a candidate only when all of these hold:

- it changes future behavior: without it, a later session would repeat the mistake;
- it is durable, not the state of one task;
- it is not already covered, and the code or docs cannot reveal it quickly;
- it is concrete: it names the trigger and the behavior wanted.

## Write

- Write the rule for the cause, not the case. Ask why the mistake was possible and write the
  rule that prevents that whole class of mistake in any task and project; a concrete case may
  appear only as an example. A request to add a session's mistakes to the rules means this.
- Put rules about how code is written in the `AGENTS.md` code rules, so implementation and review
  both apply them; phase files only point to them.
- State the behavior you want, with its trigger. A bare ban keeps the banned idea in view; keep
  "never" for hard guardrails and pair it with what to do instead.

## Route

| Learning | Goes to |
|---|---|
| How the user wants answers or collaboration, in any project | `~/agent-workflow/AGENTS.md` |
| A step or trap in one phase (planning, review, testing, ...) | the matching `workflows/*.md` |
| A project fact, command, convention, or trap | that project's file in `~/agent-workflow/profiles/` |
| Ticket status, one task's decisions, progress notes | the tool's memory or task notes, never the rules |
| A must-never or mechanical rule (naming, banned API, file location) | propose a lint rule, hook, or CI check; text is only advisory |

Do not keep a preference or correction only in tool memory: other tools and checkouts cannot see
it. Profiles are private and never published. Never put secrets, credentials, or personal data in
any rule file; describe the trap, not the value.

## Keep Rules Clear

- Prefer sharpening or merging an existing line over adding one.
- One rule lives in one place; other files link to it.
- Delete rules that proved stale or wrong.

## Apply

1. Propose the edits, one line each: file, the new or changed text, and what went wrong.
2. Apply only after the user agrees (a request to add mistakes to the rules is agreement). Edit the files in `~/agent-workflow/` directly (a project's
   `.agent-profile.md` is a link to its profile there).
3. Then commit and push the rules repository at once (the user's standing request): only the rule
   files you changed, one commit per rule, `git fetch` first, fast-forward push only.
