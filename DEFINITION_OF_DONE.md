# Definition Of Done

## Executive Summary

- The implemented behavior satisfies the issue or confirmed mini-spec.
- Tests and docs change with the behavior.
- `bun run check` is green.
- The live verifier has run before handoff and, for a `merged` delivery, on the merge commit.
- Handoff names what was validated and any residual risk.

## Done Checklist

A change is done when:

- The requested behavior works through the relevant public surface, shown by the live verifier below.
- Unit, command, or layer-specific tests cover meaningful regressions.
- Documentation reflects any changed commands, data shapes, setup, or workflow rules.
- `bun run check` passes.
- `git diff --check` passes before handoff.
- Generated skills under `.agents/skills` are only changed by the skills tool.

## Live Verifier

todomcp's user keeps their todos in a local SQLite file and works on them through the CLI, the REPL
and, once it ships ([#15](https://github.com/frostney/todomcp/issues/15)), the MCP server. The live
verifier does the same with the change, on a copy of real data, so the user's own file is never
written.

- **Scope:** a change is in scope when it changes any path under `src/`, or `package.json` or
  `bun.lock`: what the commands, the REPL, the storage and the package binary are built from. Any
  other change (documentation, skills, workflows, tests alone) has no live verifier.
- **Setup, one script per verification** (separate shell calls do not share the scratch path):
  `s=$(mktemp -d); trap 'rm -rf "$s"' EXIT`, then copy the user's database (the platform file in
  [README.md](README.md#data-location), or a legacy `todorepl` one) to `"$s/todos.db"` and note its
  `shasum`. With no database on the machine, use a fresh `"$s/todos.db"`. Every command carries
  `--data "$s/todos.db"`; without it, todomcp opens the user's own file.
- **Run:** the changed commands with `bun run todomcp -- <command> --data "$s/todos.db"`, each with
  and without `--json`. A REPL change pipes the same commands into `bun run todomcp`, one per line,
  each with `--data "$s/todos.db"`, ending with `exit`. A change to the package binary also runs it
  as installed: `bun install <checkout>` in a scratch project, then
  `./node_modules/.bin/todomcp --help`. A change with no intended behaviour change (a refactor, a
  dependency) runs `list`, `show` and `export` with `--json`, whose output matches the same commands
  from the base revision.
- **MCP:** once the server exists, a client session against the same copy: `tools/list`, then a
  call to each tool the change touches, with what it returned.
- **Pass:** each command exits with the code the changed behaviour gives (0 unless the change is to
  a failure path), its output shows the changed behaviour, and the user's database has the same
  `shasum` at the end. The handoff or delivery report gives each command and its output; the public
  pull request quotes only lines without the user's own todo text, using placeholders for it.
- **When:** before handoff on the final head, and, for a `merged` delivery, again from a checkout
  of the merge commit. todomcp is not deployed or published ([deployment](docs/deployment.md)), so
  the merged revision is the delivered result.
- **After any merge**, in scope or not: `git fetch origin <merge-sha> pull/<number>/head` (the
  merged branch is deleted), then check that the merge commit carries the pull request's own
  change: `git diff -U0 <merge-sha>^ <merge-sha>` and `git diff -U0 <merge-sha>^...<head-sha>`, each
  piped through `git patch-id --stable`, give the same non-empty id, and their `--name-status` lists
  match. On a mismatch, compare the two diffs and report the difference. For a change out of scope,
  that check is the whole after-merge check.
