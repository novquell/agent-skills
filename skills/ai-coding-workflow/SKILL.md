---
name: ai-coding-workflow
description: Use when making any code change with an AI coding agent (Claude Code, Codex, Antigravity, Cursor, Gemini CLI, or similar): writing a feature, fixing a bug, refactoring, scaffolding an app from a sketch, reviewing a diff, or debugging a failure. Enforces plan-before-code, small diffs, test-driven loops, structured multi-agent orchestration, MCP tool hygiene, and a debug loop that reasons instead of guessing.
triggers:
  - "build / add / implement this feature"
  - "fix this bug", failing test, stack trace, regression
  - "refactor", "rename", "migrate", "upgrade dependency"
  - "review my diff", "is this correct", "audit this PR"
  - "scaffold an app", "sketch to app", "prototype this"
  - "debug this", "why does this fail", "it works locally"
  - multi-agent, subagent, parallel, or orchestration tasks
---

# AI Coding Workflow

## When to use

Use this skill whenever an agent is asked to change code in a repository, or to judge code that another agent changed.

Use it for:

- Net-new features, bug fixes, refactors, and migrations of any size.
- Test authoring, flaky-test triage, and CI failure analysis.
- Scaffolding a working application from a sketch, spec, or screenshot.
- Reviewing a diff produced by you or by another model.
- Coordinating several agents or subagents over one codebase.
- Debugging where the cause is not yet known.

Skip it when the request is a throwaway one-liner you will not keep (a shell `sed`, a regex check, an exploratory `grep`), or when the task is purely read-only comprehension with no edits intended. Even then, the Operating principles still apply if you later touch a file.

The workflow scales: for a two-line fix, do Stages 0–1 in your head and run 3–5 in full. For anything touching a public interface, a database, or a payment path, run every stage and write the artifacts down.

## Operating principles

1. **Understand before you type.** Read the relevant files, the callers, and the tests before proposing an edit. If you cannot explain how the current code works, you cannot change it safely. Search first; assume nothing about file layout, naming, or conventions.
2. **Plan is cheap, rework is not.** Externalize the plan before the first edit: goal, files to touch, approach, test strategy, risks, and what you will *not* do. A plan you can read in thirty seconds saves an hour of wrong turns.
3. **Smallest diff that fully solves the problem.** Every changed line must be justified by the task. No drive-by reformatting, no opportunistic "while I'm here" refactors, no new abstractions for two call sites. Reviewability is a feature.
4. **Tests are the contract.** For behavior changes, write or update the test first, watch it fail for the right reason, then implement until it passes. Green tests that would pass without your change are worthless.
5. **Match the codebase, not your taste.** Follow existing naming, error handling, logging, module boundaries, and dependency choices. New dependencies are a decision to escalate, not a default.
6. **Verify, don't assert.** Run the tests, the linter, the type checker, and the build. Never report "done" from reading your own diff. Paste the actual command output when you claim success.
7. **One decision at a time.** When a fork has real consequences (schema change, public API break, library swap, data migration), present options with trade-offs and let the human choose. Guess freely on reversible details; ask on irreversible ones.
8. **Preserve reversibility.** Commit before large changes, keep generated artifacts out of the diff, and never rewrite history or discard uncommitted work you did not create.
9. **Report honestly.** If something is untested, say which part. If a test was skipped: say so. If the fix is a workaround, label it and note the real fix.

## Workflow stages

### Stage 0—Context

Gather the minimum context needed to act: the repo's conventions file, the entry point, the tests that cover the area, and the recent history of the files involved. State what you found in three lines and what remains unknown. If the agent supports indexed search or symbol lookup, prefer it over guessing paths.

### Stage 1—Plan

Write a short plan with these fields:

- **Goal**—the user-visible outcome, in one sentence.
- **Acceptance**—how we will know it works (tests, commands, observable behavior).
- **Touch list**—files to modify, create, delete.
- **Approach**—the change, in a few steps, with the risky step called out.
- **Non-goals**—what stays untouched.
- **Open questions**—anything that requires a human decision.

Share the plan before editing whenever the task spans more than one subsystem, introduces a dependency, or changes an interface. For small tasks, the plan can be two sentences in your reply.

### Stage 2—Red

Encode acceptance as a failing test or a failing reproduction. Run it. Confirm the failure message matches the expected reason, not an import error or a typo. If the project has no test harness, establish the cheapest deterministic check available (a script, a snapshot, a fixture) before changing behavior.

### Stage 3—Small diff

Implement in increments small enough to describe in one sentence. Prefer several focused commits over one sprawling one. After each increment: run the narrow tests for the touched area, then the broader suite if time permits. When you discover an adjacent bug, do not fix it in the same diff—note it, then ask.

### Stage 4—Verify

Run, in order: targeted tests, full test suite, linter, type checker, build. Fix what you broke. If the project runs slow or partially, run what applies and say exactly what you ran and what you did not. Re-read your own diff as a reviewer would: does each hunk earn its place?

### Stage 5—Review

Before declaring the task done, review the diff against the checklist in Rules. For high-stakes changes, request a second pass from a separate agent session or a fresh context: hand it the diff, the plan, and the acceptance criteria, and ask for defects only—not style preferences. Treat AI review as an additional signal, never as sign-off; the human owner owns the merge.

### Stage 6—Land

Write a commit message that explains *why*. Summarize the diff, the verification performed, and anything left undone. Keep the working tree clean of debug prints, commented-out code, and stray files.

## Tool notes per platform

Every platform below runs the same workflow; they differ in where context lives and how work is delegated.

| Platform | Convention file | Good at | Watch for |
|---|---|---|---|
| Claude Code | `CLAUDE.md`, project and user scope | Long task loops, subagents, hooks, MCP servers, plan-then-execute in one session | Scope creep on long sessions; keep a plan file to bound the work |
| Codex | `AGENTS.md` | Scripted, sandboxed execution against a repo | Constrained sandboxes break tests that need network or services; declare requirements up front |
| Antigravity | project settings and task/agent manager | Multi-agent task delegation, artifacts, browser-driven verification | Visual/browser verification complements tests but does not replace them |
| Cursor | `.cursor/rules`, inline `@` references | Fast in-editor edits with rules pinned to paths | Rules drift from reality; keep them short and current |
| Gemini CLI | `GEMINI.md` | Terminal-driven exploration, large-context reading | Check tool permissions before letting it run commands |

Practical guidance that transfers:

- **Context files** (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursor/rules`) should hold build commands, test commands, code style, and hard constraints—nothing aspirational. Keep them under a page. Update them when the workflow changes, and treat them as part of the diff when you learn something durable.
- **Plan mode / read-only mode** is the right place for Stage 0–1. Do not let an agent with write access start exploring.
- **Subagents and parallel agents**: give each one a disjoint file set and a written objective, or expect merge conflicts and duplicated work. One agent per bounded task; a coordinator agent that only plans and integrates.
- **MCP tools**: connect what the workflow genuinely needs (issue tracker, docs, database, browser). Every added server widens the blast radius and the context cost. Read tool descriptions before use, prefer narrow, read-only tools, and confirm before any write to external systems.

## Tool notes

- **Claude Code / Codex**: terminal agents; give them the repo, the failing test, and the constraint. Review diffs before accepting.
- **Antigravity**: multi-agent orchestration; assign one bounded task per agent, coordinator integrates.
- **Cursor / IDE agents**: best for in-file edits with full project context; keep rules files updated.
- **Gemini / AI Studio**: rapid prototyping, sketch-to-app, long-context codebase Q&A.

## Rules

- Never commit code you have not read.
- Never let the agent invent APIs, library functions, or config keys — verify against docs.
- Secrets never go in prompts, code, or commits.
- If tests fail twice the same way, stop and re-plan instead of retrying blindly.
