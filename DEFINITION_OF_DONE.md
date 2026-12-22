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

- **Scope:** every change to what the commands, the REPL, the storage or the package binary do
  (`src/`, `package.json`). A change that touches none of them (documentation, skills, workflows,
  tests alone) is out of scope: confirm its text on `main` instead.
- **Data:** copy the user's database (the platform data file in [README.md](README.md#data-location), or a
  legacy `todorepl` one) into a directory made with `mktemp -d`, and pass that copy with
  `--data <copy>`. With no database on the machine, use a fresh file there. Never run a writing
  command without `--data`.
- **Run:** the issue's commands with `bun run todomcp -- <command> --data <copy>`, each with and
  without `--json`, and the same commands in the REPL (`bun run todomcp`, each command with
  `--data <copy>`) when the change touches it. A change to the package binary also runs it as installed:
  `bun install <checkout>` in a scratch project, then `./node_modules/.bin/todomcp --help`.
- **MCP:** once the server exists, a client session against the same copy: `tools/list`, then a
  call to each tool the change touches, with what it returned.
- **Record:** the pull request gives each command and its output for the changed behavior; it passes
  when the output shows that behavior and the user's own database is unchanged.
- **When:** before handoff on the final head, and, for a `merged` delivery, again on a checkout of
  the merge commit. todomcp is not deployed or published ([deployment](docs/deployment.md)), so the
  merged revision is the delivered result.
