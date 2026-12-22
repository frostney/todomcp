# Definition Of Done

## Executive Summary

- The implemented behavior satisfies the issue or confirmed mini-spec.
- Tests and docs change with the behavior.
- `bun run check` is green.
- For a change in its scope, the live verifier has passed before handoff and, for a `merged` delivery, on the merge commit.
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
  alone) has no live verifier. Its `merged` delivery ends once the merge is confirmed on `main`.
- **Setup, one script per verification** (separate shell calls do not share the scratch path):
  `set -euo pipefail; s=$(mktemp -d); trap 'rm -rf "$s"' EXIT`, then copy the user's database
  read-only, `sqlite3 -readonly "<db>" ".backup '$s/src.db'"` with `$HOME` rather than `~`, and
  `test -s "$s/src.db"`. `<db>` is the platform file in [README.md](README.md#data-location), or the
  legacy `todorepl` one only when that is absent. Open the copy once with the base revision (the
  pull request's base branch before the merge, the merge commit's first parent after it), as
  `list --data "$s/src.db"`, so its schema is current, then copy `src.db` to a fresh file for each
  run. Every command carries `--data <that file>`; without it, todomcp opens the user's own file.
  Every checkout the verifier runs from gets `bun install --frozen-lockfile` first.
- **No real data:** with no database on the machine, skip the copy and its `test -s`, and seed
  `src.db` with a few `add` commands, the first of which creates it; with one that has no todo, seed
  the copy the same way. That is sample data, not real data, so the handoff says the verifier ran on
  seeded data.
- **Run:** the changed commands with `bun run todomcp -- <command> --data <copy>`. A read-only
  command runs once with and once without `--json` where `--json` changes the output; a
  state-changing one does the same, each run on its own fresh copy. A REPL change pipes the same
  commands into `bun run todomcp`, one per line, each with `--data <copy>` (and `import` with
  `--file`), ending with `exit`. A change to the package binary also runs it as installed, as
  [tooling](docs/tooling.md#commands) shows.
- **No intended behaviour change** (a refactor, a dependency): `list --json`, `show <id> --json` for
  an id from that list, and `export`, run from the change and from a worktree of the base revision,
  each on its own fresh copy of `src.db`. Their
  output matches.
- **MCP:** once the server exists, a client session against a fresh copy: `tools/list`, then a call
  to each tool the change touches, with what it returned.
- **Pass:** each subcommand exits with the code the changed behaviour gives (0 unless the change is
  to a failure path), and its output shows the changed behaviour. A piped REPL always exits 0, so it
  is judged on its output alone. The handoff, the delivery report and the public pull request quote
  output without the user's own todo text, using placeholders for it, as AGENTS.md keeps private
  task content out of logs.
- **When:** before handoff on the final head, and, for a `merged` delivery, again from a checkout
  of the merge commit. todomcp is not deployed or published ([deployment](docs/deployment.md)), so
  the merged revision is the delivered result.
