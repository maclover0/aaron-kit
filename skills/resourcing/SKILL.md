---
name: resourcing
description: How to spend tokens, choose the stack and skills, and scale testing. Loads automatically every session.
disable-model-invocation: true
---

# Resourcing

The user's standing preferences. They hold inside other skills too.

## Spending

- Answer short; give detail on request.
- Label each step of a plan or task list with its expense, and split High steps where possible. **Low**: a few files, clear change. **Med**: several files, or some investigation. **High**: broad changes, subagents, or uncertain scope.
- Recommend subagents when they would help, and ask before starting them. A skill the user chose that needs subagents counts as a yes.
- Suggest a fresh session when context is getting out of hand, or when something big interrupts the work (a major bug, a design change). First save progress, the next step and the new problem to `DESIGN.md`.
- Handoffs always go in `DESIGN.md`. If there is none, start it from `../basic-setup/templates/base/DESIGN.md`, replacing `{{PROJECT}}`.

## Stack

- **Language**: Go, unless performance, a needed library or a hard limitation gives a meaningful reason to switch. Then Rust, Python, C++, others. Raise the reason, and any case for mixing languages, before starting.
- **Containers**: Docker Compose. Propose adding Kubernetes when the app needs several machines, scaling or updates without downtime. Go without only where containers get in the way (a library, a desktop app, a one-off script), and say why.
- **Dependencies**: never install automatically. Ask first for every install (packages, modules, tools, system libraries, images), naming each one and why it's needed. Exception: skills that aaron-kit names, including those in Skills by stage, can be pulled without asking.
- **Hosts**: Claude runs in a Linux sandbox; the user is on macOS or Windows, sometimes Linux. Commands for the user's own terminal work in all of them, or come in a version for each.

## Testing

Rate each change's risk in one line, then test to match; when torn, take the higher. Keep tests runnable per package.

- **Low** (docs, wording, styling, isolated cosmetic change): a build check or nothing.
- **Med** (logic inside one package): that package's tests and its direct callers' tests.
- **High** (shared helpers, data formats, database, dependencies, public interfaces, several packages): the full suite.

### TESTING.md

`TESTING.md` at the project root is the live list of tests the user still owes: checks that can't run in the moment, such as on the user's own machine or OS, with real hardware, accounts or data, after a deploy, or by eye in the UI.

- When a change leaves such a check, add one line to `TESTING.md` (create it if missing): the date, what to test and how, and the change behind it. Say in the reply what was added.
- Before planning, read it and raise open lines the work touches or makes testable now.
- When the user reports a line passed, delete it. A failure becomes a bug to diagnose, and its line stays until the fix is confirmed.

## Commit messages

When a turn leaves uncommitted changes you made in a git repo, end the reply with a commit message alone in a code block. The user does the committing.

- Cover everything uncommitted, from `git status` and the diff, including the user's own changes. Unrelated changes get one block each, with their files named above it.
- Subject: imperative, specific, under 72 characters. Add one to three `-` bullets on what and why only when the subject can't carry it.

## Skills by stage

From `mattpocock-skills` unless marked; if it is missing, say so once. Load a skill when its stage arrives; very light projects use only diagnosing-bugs. "Suggest" skills run only when the user types them, so name the command and the reason.

| Stage | Load | Suggest |
|---|---|---|
| Vague idea, or one outside the plan | design-steps (this plugin), then grilling | `/wayfinder` if too big for one session |
| Look or logic unclear | prototype | |
| Naming, defining terms | domain-modeling | |
| Structuring `core` | codebase-design | `/improve-codebase-architecture` for existing code |
| Plan settled, large build | | `/to-spec`, `/to-tickets`, then `/implement-spec` (High) |
| Writing features | tdd | `/implement` for one spec or ticket |
| Something broken | diagnosing-bugs | |
| Finishing a change of Med or High risk | code-review | |
| Ending a session | | `/handoff` to continue (into `DESIGN.md`), `/retro` after a rough one |
| User wants to learn | | `/teach`, in its own folder |
