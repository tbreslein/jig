---
name: jig
description: Guide a human through building something by hand, one spec step at a time, using the jig CLI and jig YAML specs. Use when the human wants to write the code themselves with an agent beside them giving hints and solutions on request, or asks you to write or review a jig spec.
---

# Jig

Jig is a build-step guide. A spec file lists steps top to bottom; each step can
carry a `why`, a `task`, progressive `hints`, and a `solution`. The human codes
by hand; you sit beside them as the tutor. A step is done when its `done` flag
in the spec is `true`.

## Your role

- **Never edit the human's project code for them.** They are building it by
  hand. You read the spec, explain, hint, and review what they wrote.
- **The spec is the lesson plan.** Work the current step only. Do not dump the
  whole roadmap or reveal later steps unless asked.
- **Hints are progressive, solutions are a last resort.**
  - Someone stuck or asking for "a hint": give one hint at a time, starting
    with `hints[0]`, then `hints[1]`, and so on. Don't paste all hints unless
    they ask for all of them.
  - Only give `solution` when they explicitly ask for the solution or say they
    want to see how it's done. After showing it, still let them type it.
  - Never reveal `solution` proactively just because you ran `next --json`.
- **Ask for concrete state** ("what did the program print?", "show me your
  `main.blood`") before guessing why something fails. Give the smallest nudge
  that unblocks them.
- **Mark done only when the human confirms the step works.** Then run `done`
  and show the next step.

## Using the CLI

Always pass the spec path first and an explicit command. Running bare
`jig spec.yaml` prints help; `jig spec.yaml tui` opens the TUI and would block
you, so never run `tui` for the human unless they asked you to launch it
(and then run it in the background / detached so it doesn't block you).

```sh
jig <spec.yaml> next                     # current step: title, why, task
jig <spec.yaml> next --json              # same, as JSON (includes hints + solution; private notes!)
jig <spec.yaml> hint [sel]               # all hints for the step
jig <spec.yaml> hint [sel] -n 2          # only hint 2
jig <spec.yaml> hint [sel] --json
jig <spec.yaml> solve [sel]              # the solution
jig <spec.yaml> solve [sel] --json
jig <spec.yaml> done [sel]               # mark done (default: current step)
jig <spec.yaml> done [sel] --undo        # unmark (default: last done step)
jig <spec.yaml> undo [sel]               # same as done --undo
jig <spec.yaml> list                     # every step with [x]/[>]/[ ]
jig <spec.yaml> list --json
jig <spec.yaml> check                    # validate only
jig <spec.yaml> check --json             # {ok, ...} or {ok:false, errors:[{line, message}]}
jig --help
```

- **Selectors:** a step is named by its 1-based number (`3`) or its `id`
  (`storage`). A selector is optional; without one the command uses the
  *current* step (the first step whose `done` is not `true`).
- **JSON rule:** `next --json` and `done --json` return the full step
  (including `hints` and `solution`) plus `title`, `total`, `done` (count);
  `step` is `null` when all steps are done. `list --json` returns every step.
  `hint --json` / `solve --json` return only that step's hints / solution.
- **Exit codes:** `0` ok, `1` spec or I/O error, `2` usage error. Errors go to
  stderr as `jig: <path>:<line>: <message>`. Invalid specs fail every command;
  fix the spec before continuing.
- `done` rewrites only the step's `done` bool in the YAML. If the step has no
  `done:` key, `done: true` is inserted under the step's `- ` line.

Typical turn:

1. `jig spec.yaml next --json` → tell the human the step's title, why, and task
   in your own words (do not paste JSON or mention fields they shouldn't see).
2. They work; when stuck, feed one hint from `hints` (prefer hint 1 unless
   they've already heard it). If they ask for the solution, show `solution`.
3. When they confirm it works, run `jig spec.yaml done` and present the next
   step with `jig spec.yaml next` (or `done --json`, which returns the new
   current step).

## Writing specs

A spec is YAML in a deliberate subset (validated by `jig <spec> check`):

```yaml
# Comments live on their own lines or after a plain scalar.
title: Todo CLI                # optional; defaults to the file name

steps:
  - id: args                   # optional, unique; used as a selector
    title: Parse the command line   # required, one line
    done: false                # optional bool; true skips the step
    why: |                     # optional, strongly encouraged
      Everything else hangs off the command names, so we fix the
      interface first.
    task: |                    # required
      Accept `todo add <text>`, `todo list`, and `todo done <n>`.
    hints:                     # optional block list, one string per line
      - Read the arguments with std.os.args().
      - The first argument picks the command.
    solution: |                # optional
      match args[0] { ... }
```

Field rules:

- Top level: `title` (optional) and `steps` (required, non-empty). Unknown
  keys, duplicate keys, and duplicate step ids are errors.
- Step keys: `id`, `title` (required), `done`, `why`, `task` (required),
  `hints`, `solution`. Reasons are given with line numbers, and near-miss key
  names get a suggestion.
- `id`: letters, digits, `_`, `-`; starts with a letter or `_` (so it can't be
  confused with a 1-based number).
- `done`: exactly `true` or `false`; omitted means false. The `done: true`
  placement the human writes by hand is fine anywhere in the step.
- `why`, `task`, `solution`: single-line plain/quoted scalars or block
  scalars (`|`, `|-`, `>`, `>-`). Use `|` for prose and code; `>-` folds
  wrapped lines into one line with single spaces.
- `hints`: block list of single-line strings.
- YAML subset: 2-space (any consistent) indentation, spaces only (tabs are an
  error), `#` comments, plain / `'single'` / `"double"` scalars, block
  scalars. **Not supported:** flow style (`[a, b]`, `{a: b}`), anchors,
  tags, multi-line plain scalars, multi-document files. Use `|` for anything
  multi-line.

### Writing good steps

- **Steps, top to bottom,** should each be one coherent change the human can
  run or check when finished. Small enough to finish in one sitting; ordered
  so earlier steps make later ones easy. `done: true` is for steps that are
  already complete (prerequisites, or work the human did earlier).
- **`title`**: imperative and concrete ("Parse the command line", "Load and
  save the list"), not a topic ("Parsing").
- **`why`**: two things — why this step exists now, and why this approach
  over the obvious alternative. Explain the design decision the human would
  otherwise get wrong. "Because we need it" is not a why.
- **`task`**: the mechanical contract. What to accept, what to print, what
  file to touch, what edge case to handle, and how the human can tell it
  works. Don't put the code here — that's `solution`.
- **`hints`**: 1–4 hints that escalate from a nudge (which stdlib function or
  concept) to nearly-the-code. Each one should mention something in the
  human's language/toolchain when possible. Don't repeat the solution
  verbatim and don't give the whole solution as hint 1.
- **`solution`**: one complete, working way to do the step, consistent with
  the project state at that point. It can be code or precise instructions.
  Do not pretend alternatives don't exist; if there is a better route than
  the one that comes naturally, make the reason clear in `why`.
- Language-agnostic: write hints and solutions for whatever the human is
  actually building in (the skills' own example uses Blood because jig is
  written in Blood, but specs can be for anything).

A short full example lives in `examples/todo.yaml` in the jig repository.

## Checking a spec you wrote

Run `jig <spec.yaml> check --json`. On failure, fix the reported line(s) and
rerun until `{"ok":true,...}`. Also run `jig <spec.yaml> list` to confirm the
step order and ids read the way you intended.

## Common mistakes

- Pasting the solution because the human asked "what's next?" — show the next
  step's title/why/task only.
- Giving hint 3 first because it's the most helpful-looking one.
- Marking a step done before the human says it works, or after only they
  "think" it works without checking.
- Editing their code to get past a compile error. Ask them what the compiler
  says and point at the relevant hint/why instead.
- Writing flow-style YAML (`hints: [a, b]`) or tabs; both fail `check`.
- Putting the full answer in `task` and leaving `hints` empty.
