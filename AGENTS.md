# Agent Instructions

## Hard Constraints

- Always validate. If source code is available, validate with source code.
- Bun is the only package manager and runtime for this repository; do not add npm, pnpm, or yarn lockfiles. The one exception is the weekly skills refresh workflow, which runs known-good-route's updater and the skills CLI on Node in CI; it adds no dependency or lockfile.
- The CLI is built with TypeScript and Stricli. Do not replace Stricli without a documented product reason.
- This is a local-first todo substrate for agent harnesses (MCP server primary, CLI secondary). Do not add a web, desktop, or mobile UI.
- SQLite is the state of record for todo status, dates, and ordering; the OKF bundle records context and rationale, never state.

## Runtime / Commands

Run the real gate before handing off:

```sh
bun install
bun run check
```

A change in the live verifier's scope also passes it before handoff
([Definition of Done](DEFINITION_OF_DONE.md#live-verifier)).

Useful focused commands:

```sh
bun run todomcp -- --help
bun test
bun run lint
bunx tsc --noEmit
```

## Code Organization

- `src/cli/` owns Stricli command routing, terminal output, and the REPL shell entrypoint.
- `src/app/` owns application services (todo/category/kind) shared by command mode and the REPL.
- `src/domain/` owns todo, category, kind, date, and time domain types and validation.
- `src/storage/` owns local persistence contracts and implementations.
- `docs/` owns architecture, tooling, and implementation planning.
- `.agents/skills/` contains generated or project-local skills used by agents.

## Testing

- Use `bun test`.
- Co-locate unit tests beside the public module they exercise, using `*.test.ts`.
- Reserve top-level test folders for future end-to-end or layer-specific suites.
- Prefer testing the domain parser/validation and CLI command behavior over implementation details.

## Safety / Boundaries

- Local todo data must stay on the local machine unless an explicit export or sync feature is implemented.
- Do not write secrets or private task content into logs, docs, examples, or test snapshots.
- Agent-facing output should support automation: stable text for humans, JSON for tools where commands return structured data.

<!-- known-good-route:agents:begin -->

## Agent skills

Generated from the `metadata.agents-role` and `metadata.agents-text` of the skills installed in `.agents/skills`. Edit outside the `known-good-route:agents` markers only.

Delivery (defaults, no `ORCHESTRATION.md`): entry points that develop, review, test or publish a change continue through `/deliver` to the `merged` endpoint. A defaulted setting gives way to a default stated in the person's standing global agent instructions.

- Start with `/create-issue`: File a project-aligned GitHub issue from a short description.
- Start with `/create-pr`: Publish the current change as a pull request and bring it to ready for review.
- Start with `/implement`: Develop an issue or idea until its requirements are verified.
- Start with `/update-pr`: Push new changes to an existing pull request and refresh its metadata.

<!-- known-good-route:agents:end -->
