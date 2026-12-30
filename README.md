# Jig

Build things by hand with an agent beside you.

Jig reads a YAML spec of build steps and shows you one step at a time: the
task, why it exists and why this way, optional hints, and a solution you can
peek at when you're stuck. You do the coding. A CLI gives an agent the same
window and a skill teaches it to tutor without doing the work for you.

Zero dependencies: written in Blood using only the standard library.

## Run it

```sh
nix develop          # or let direnv load .envrc
blood build -o jig   # produces ./jig
./jig examples/todo.yaml tui
```

The spec path always comes first:

```sh
jig examples/todo.yaml tui              # step-by-step TUI, watches the file
jig examples/todo.yaml next             # current step: title, why, task
jig examples/todo.yaml next --json      # machine-readable (includes hints + solution)
jig examples/todo.yaml hint [-n N]      # hints for the current step (or -n for one)
jig examples/todo.yaml solve            # solution for the current step
jig examples/todo.yaml done [sel]       # mark done (default: current step)
jig examples/todo.yaml done [sel] --undo  # or: undo [sel]
jig examples/todo.yaml list             # every step with [x] / [>] / [ ]
jig examples/todo.yaml check            # validate the spec
jig --help
jig skill                               # print the agent skill (markdown) to stdout
jig examples/todo.yaml                  # prints help
```

A step can be named by its 1-based number or its `id`; commands that take a
selector default to the current step (the first step whose `done` is not
`true`). `--json` works on every command. Exit codes: `0` ok, `1` spec or I/O
error, `2` usage error.

Only `done` is persisted, in the spec file itself. Hints revealed and the
solution toggle live in TUI memory for the current step.

## Spec file

```yaml
# Comments live on their own lines or after a plain scalar.
title: Todo CLI            # optional; defaults to the file name

steps:
  - id: args               # optional; unique selector
    title: Parse the command line
    done: true             # optional bool; true skips the step
    why: |
      Everything else hangs off the command names, so we fix the
      interface first.
    task: |
      Accept `todo add <text>`, `todo list`, and `todo done <n>`.
    hints:
      - Read the arguments with std.os.args().
      - The first argument picks the command; the rest is its payload.
    solution: |
      match args[0] { ... }
```

- Top level: `title` (optional), `steps` (required, non-empty).
- Step: `title` and `task` required; `id`, `done`, `why`, `hints`
  (block list of one-line strings), `solution` optional.
- YAML subset: block mappings and lists, plain/single/double-quoted scalars,
  `|`, `|-`, `>`, `>-` block scalars, `#` comments, spaces only. No flow style
  (`[a, b]`, `{a: b}`), anchors, tags, or multi-line plain scalars. Errors name
  the line; unknown keys suggest the nearest valid one.
- `done` edits only touch the step's boolean token (or insert `done: true`
  under the step's `- ` line) and write atomically. Everything else in the
  file is left byte-for-byte as written.

See `examples/todo.yaml` for a complete worked spec and
`examples/wordfreq.yaml` for a shorter one (a `wordfreq` CLI in Blood) to play
through.

## TUI

`jig <spec.yaml> tui` takes over the terminal (alternate screen, raw mode) and
polls the spec file every 200 ms, so edits from your editor show up as you
save. A broken spec mid-edit keeps the last good view and shows the parse
error on the bottom line until it parses again.

```
 d done · h hint · s solution · u undo · j/k scroll · ? help · q quit
```

- `d` or Enter marks the current step done and advances; `u` reopens the last
  done step.
- `h` reveals the next hint; `s` toggles the solution; `j`/`k` or arrows
  scroll; `?` shows the key list; `q` or Ctrl-C quits and restores the
  terminal.
- Honors `NO_COLOR`.

## Agent skill

`jig skill` prints the agent-facing guide (markdown with `name`/`description`
frontmatter) to stdout; it needs no spec path. The guide covers running the
CLI, tutoring rules (never edit the human's code, one hint at a time, solution
only on request, mark done only on confirmation), and writing specs. Install it
where your agent looks for skills, for example:

```sh
mkdir -p ~/.config/opencode/skills/jig
./jig skill > ~/.config/opencode/skills/jig/SKILL.md
```

## Development

```sh
blood test     # unit tests + edit/CLI round trips
blood check
blood lint
blood build -o jig
```

Layout: `yaml.blood` (line/scalar reader), `spec.blood` (model, parser,
validation, selectors), `edit.blood` (in-place `done` rewrite), `render.blood`
(text + JSON output, help), `skill.blood` (the embedded agent skill),
`cli.blood` (argv parsing and commands), `tui.blood` (pure layout/keys/reducer
+ raw-mode poll loop), `main.blood`.

Known limits: wrapping counts combining marks as zero width and every other
Unicode scalar as one cell, so wide (CJK) and emoji cells can misalign; spec
files are expected to use LF line endings; the TUI watches by re-reading the
file, not OS file events.

## License

MIT — see [`LICENSE`](LICENSE).
