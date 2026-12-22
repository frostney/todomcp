# Definition Of Done

## Executive Summary

- The implemented behavior satisfies the issue or confirmed mini-spec.
- Tests and docs change with the behavior.
- `bun run check` is green.
- For a change in its scope, the live verifier has run before handoff and, for a `merged` delivery, on the merge commit.
- Handoff names what was validated and any residual risk.

## Done Checklist

A change is done when:

- The requested behavior works through the relevant public surface, shown by the live verifier below for a change in its scope.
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

- **Scope:** a change is in scope when it changes any path under `src/` other than `*.test.ts` and
  `*-test-harness.ts`, or `package.json` or `bun.lock`: what the commands, the REPL, the storage and
  the package binary are built from. Any other change (documentation, skills, workflows, tests
  alone) has no live verifier: for it, `merged` ends at the merge `/deliver` confirms on `main`.
- **Setup, one script per verification** (separate shell calls do not share the scratch path):
  `s=$(mktemp -d); trap 'rm -rf "$s"' EXIT`, then copy the user's database read-only with
  `sqlite3 -readonly <db> ".backup '$s/todos.db'"`: the platform file in
  [README.md](README.md#data-location), or the legacy `todorepl` one only when that is absent. With no
  database on the machine, seed a fresh `"$s/todos.db"` with a few `add` commands first. Every
  command carries `--data "$s/todos.db"`; without it, todomcp opens the user's own file.
- **Run:** the changed commands with `bun run todomcp -- <command> --data "$s/todos.db"`. A
  read-only command runs with and without `--json` where `--json` changes the output; a
  state-changing one runs once per mode, each on a fresh copy. A REPL change pipes the same commands
  into `bun run todomcp`, one per line, each with `--data "$s/todos.db"`, ending with `exit`. A
  change to the package binary also runs it as installed: `bun install <checkout>` in a scratch
  project, then `./node_modules/.bin/todomcp --help`.
- **No intended behaviour change** (a refactor, a dependency): `list --json`, `show <id> --json` for
  an id from that list, and `export`, run from the change and from a worktree of the base revision
  (after `bun install --frozen-lockfile`), each against its own fresh copy, since opening a file can
  move its schema forward. Their output matches.
- **MCP:** once the server exists, a client session against the same copy: `tools/list`, then a
  call to each tool the change touches, with what it returned.
- **Pass:** each subcommand exits with the code the changed behaviour gives (0 unless the change is
  to a failure path), and its output shows the changed behaviour. A piped REPL always exits 0, so it
  is judged on its output alone. The handoff, the delivery report and the public pull request quote
  output without the user's own todo text, using placeholders for it, as AGENTS.md keeps private
  task content out of logs.
- **When:** before handoff on the final head, and, for a `merged` delivery, again from a checkout
  of the merge commit. todomcp is not deployed or published ([deployment](docs/deployment.md)), so
  the merged revision is the delivered result.
