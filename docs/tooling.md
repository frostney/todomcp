# Tooling

## Executive Summary

- Bun 1.4.0 is the runtime and package manager.
- `bun run check` is the full local gate.
- Biome 2.5, TypeScript 7, Fallow, markdownlint, link checks, duplication checks, and drift checks are wired into validation.
- Lefthook runs staged-file autofix for TypeScript, JSON, and project-authored Markdown.

## Commands

Install dependencies:

```sh
bun install
```

Run the CLI:

```sh
bun run todomcp -- --help
```

Run tests:

```sh
bun test
```

Run the full local gate:

```sh
bun run check
```

Validate the package binary from another Bun project:

```sh
bun install /path/to/todomcp
./node_modules/.bin/todomcp --help
```

## Tool Choices

- Bun 1.4.0 is the runtime and package manager.
- TypeScript 7 is strict and runs with `moduleResolution: "Bundler"`.
- Stricli powers command routing.
- Biome 2.5 owns formatting and linting.
- Fallow provides repository quality evidence.
- Lefthook runs staged-file autofix on commit.

## GitHub Actions

CI uses `oven-sh/setup-bun` with Bun 1.4.0, installs with `bun install --frozen-lockfile`, and runs
`bun run check`. The local check script remains the source of truth for tests, Biome, TypeScript,
Markdown, link checks, duplication checks, drift checks, and Fallow.

`.github/workflows/update-project-skills.yml` refreshes the vendored Agent Skills each Monday
through known-good-route's reusable workflow, which runs the pinned skills CLI on Node. It opens or
updates one draft pull request on `automation/update-agent-skills`, returns it to draft when it adds
a commit, opens one issue when a refresh is blocked, and never merges. It publishes as the skills
GitHub App (the `SKILLS_APP_ID` variable and `SKILLS_APP_PRIVATE_KEY` secret), so the pull
request's runs start on their own; with the workflow's own token GitHub would hold them until
someone approved them in the merge box.

## Documentation Checks

Project-authored Markdown is linted with `markdownlint-cli2`.

Generated skill files under `.agents/skills` are excluded from markdownlint because they are
materialized by `bunx skills`; update them with the skills tool instead of editing them by hand.

Internal Markdown links are checked by `scripts/check-links.ts`. External links are intentionally
out of scope for the fast local gate until the project needs network-mode documentation checks.

## Duplication Check

`jscpd` checks copy-paste duplication across source, scripts, docs, and root Markdown using
`.jscpd.json`. The threshold starts at 3% to keep the young codebase honest without treating
generated skills as authored source.

## Drift Check

`scripts/check-drift.ts` checks that the documented project structure matches the actual repository.
It verifies governance files, docs template files, agent symlinks, Bun-only lockfiles, required
package scripts, CI presence, package binary wiring, and generated-skill handling.

## Code Review (CodeRabbit)

CodeRabbit reads `.coderabbit.config.ts`, which inherits the central `frostney/coderabbit` settings
and the web-UI settings (`inheritance: true`) and excludes the vendored Agent Skills from review,
using the shared `excludeVendoredSkills` function from `frostney/coderabbit`. Every skill listed in
`skills-lock.json` is installed from upstream by the skills tool, so findings on it belong upstream.
A skill under `.agents/skills` that the lock does not list is project-authored and is reviewed like
any other file. The config reads the lock through `skills-lock.yaml`, a symlink, because the config
sandbox imports `.yaml` but not `.json`.

The config imports `@coderabbitai/config`, which only exists in CodeRabbit's sandbox, so Biome
(`biome.json`) and Fallow (`.fallowrc.json`) skip `.coderabbit.config.ts`; TypeScript never sees it
because `tsconfig.json` only includes `src/` and `scripts/`.
