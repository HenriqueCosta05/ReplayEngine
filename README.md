<h1 align="center">QAMachine</h1>
<h3 align="center">Record user journeys on any website with Playwright and replay them as test suites</h3>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
</p>

Blackbox Playwright-powered CLI for recording user journeys on any website,
saving them as reusable **templates**, grouping them into **playbooks**, and
running them under different locally-registered user **profiles**. Record a
journey by driving `playwright codegen` against a live site; promote a
recorded journey into a parameterized template so the same flow can be
replayed with different input values; compose journeys and templates into a
playbook that runs a whole suite in one command with pass/fail/skip
reporting; and register profiles (anonymous, storage-state-based, or backed
by a login journey) so recordings and runs can carry an authenticated
session without re-logging-in every time.

See `docs/ARCHITECTURE.md` for the Clean Architecture layer boundaries and
the codegen/interpreter design decision.

## How it works

![Journeys become templates, playbooks group them, and runs execute on Playwright with an optional profile](.github/assets/concepts.svg)

> **Note:** values typed during a recording are stored as plain text in the data directory (`QAMACHINE_HOME`, or `./.qamachine`). Do not record real passwords, and keep that directory out of version control (the included `.gitignore` only excludes traces).

## Requirements

- Node.js >= 18
- npm

## Install

```sh
npm install
```

## Build

Compiles TypeScript (`bin/**/*.ts`, `src/**/*.ts`) to `dist/`:

```sh
npm run build
```

## Test

Runs the fast, zero-I/O domain and application-layer test suite
(`src/**/*.test.ts`, `test/unit/**/*.test.ts`):

```sh
npm test
```

Runs the adapter test suite that touches a real filesystem/browser
(requires Playwright browsers to be installed; excluded from `npm test`
so the default suite stays fast):

```sh
npm run test:e2e-adapters
```

## Lint

Runs ESLint, including `eslint-plugin-boundaries` Clean Architecture
enforcement (`domain`/`application`/`adapters`/`infrastructure` import
rules):

```sh
npm run lint
```

## Dev

Runs the CLI entrypoint directly from TypeScript source via `tsx`, without
a build step:

```sh
npm run dev -- <command> [options]
```

## Status

All planned features are implemented and wired up: the `qamachine` CLI
exposes 21 subcommands across `record`/`journey`, `template`, `playbook`,
and `profile`. See [docs/plan-qamachine-cli.md](docs/plan-qamachine-cli.md) for the
implementation plan this was built from.

## Prerequisite: Playwright browsers

Every command that touches a real browser (`record`, `journey run`,
`template run`, `playbook run`, `profile refresh`) needs Playwright's
browser binaries installed once:

```sh
npx playwright install
```

## Commands

Run `qamachine <command> --help` for the full option list; see
`src/composition-root/cli.ts` for the exact command/option surface. One
realistic example per feature group:

### `record` / `journey`

Record a journey by driving `playwright codegen` against a live site, then
manage and replay what was recorded:

```sh
qamachine record https://example.com --name "Sign up flow"
qamachine journey list
qamachine journey run <journeyId> --keep-trace
```

### `template`

Promote a recorded journey into a parameterized template, then instantiate
and run it with different input values:

```sh
qamachine template create --journey-id <journeyId> --name "Sign up" --param "1.value=username:required"
qamachine template run <templateId> --param username=alice
```

### `playbook`

Compose journeys and templates into an ordered suite that runs as one
command with pass/fail/skip reporting:

```sh
qamachine playbook create --name "Smoke suite"
qamachine playbook add-entry <playbookId> --journey <journeyId>
qamachine playbook run <playbookId>
```

`playbook run` always exits `0`, even when one or more entries fail — its
`--json`/human output is the source of truth for pass/fail, unlike
`journey run`/`template run`, which exit `1` on a failed run.

### `profile`

Register a locally-stored auth identity (anonymous, an existing
`storageState.json`, or a login journey to replay) so recordings and runs
can carry an authenticated session:

```sh
qamachine profile add --name admin --auth-type storageState --storage-state-path ./admin-state.json
qamachine journey run <journeyId> --profile <profileId>
```
