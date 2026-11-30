# AGENTS.md

An npm-workspaces monorepo for the `@vantreeseba/graphql-mocks` toolkit: mock data from a GraphQL schema,
wired as a graph, and a codegen plugin that types it.

## Commands

Run from the repo root. Each fans out across the workspaces; add `-w packages/<name>` to a package's own
script to scope it (`npm run test -w packages/graphql-mocks-codegen`).

| | |
| --- | --- |
| `npm install` | installs every workspace |
| `npm test` | Vitest, all packages |
| `npm run typecheck`, `npm run typecheck:tests` | sources, then tests |
| `npm run coverage` | Vitest with v8 coverage; fails under the floors |
| `npm run build` | compiles every package to its own `dist/` with `tsc` |
| `npm run check` | Biome lint and format check, whole repo |
| `npm run llms` | writes each package's `llms.txt` from its pages and exports; gitignored |
| `npm run docs:check` | page sizes, links, READMEs and what ships, per package and for the repo; run `llms` first |

Each package's `prepack` runs `build` and `llms`, so a published `llms.txt` always matches.

## Stack

TypeScript 5 in strict mode, Vitest, Biome 1, npm workspaces, shared tooling in the root `package.json`. The
runtime is ESM only. The codegen package ships ESM and CommonJS. Peer dependencies and why they are what
they are: [conventions](_agents/conventions.md#peer-dependencies).

## Layout

| Path | Holds |
| --- | --- |
| `packages/graphql-mocks/` | the runtime, plus the optional `/apollo` entry |
| `packages/graphql-mocks-codegen/` | the GraphQL Code Generator plugin |
| `packages/*/src/` | sources, one module per responsibility. `index.ts` is the public API |
| `packages/graphql-mocks/src/apollo/` | the only place that imports `@apollo/client` |
| `packages/graphql-mocks/src/test/` | the shared test schema; tests sit beside their modules |
| `packages/graphql-mocks-codegen/test/` | that package's tests |
| `packages/*/_agents/docs/` | pages for agents using that package; they ship with it |
| `_agents/` | conventions for work in this repo |
| `docs/` | the human getting-started guide |
| `site/` | the GitHub Pages site, an Eleventy project of its own |

## Always

- Run `npm run check`, `npm run typecheck`, `npm run typecheck:tests` and `npm test` before a commit, and
  `npm run llms` and `npm run docs:check` after a docs change.
- Update `_agents/docs/` with an API change: the package's page for it, and the doc comment, since `llms.txt`
  is generated from both. Update `docs/getting-started.md` only when the guided path changes, and
  `context7.json` when one of its few rules does.
- Export through the package's `src/index.ts`.
- Read [`_agents/conventions.md`](_agents/conventions.md) before changing behaviour, and keep it true.
- Use semantic commits (`feat:`, `fix:`, `chore:`, `test:`, `docs:`). They drive the release.
- Integrate remote changes with a merge: `git pull --no-rebase`. A natural fast-forward is fine.

## Ask first

- A new dependency or peer, or a public API change.
- Moving `docs/getting-started.md`.

## Never

- Rebase.
- Import `@apollo/client` from the root entry.
- Add lodash. Inline the utility.
- Run `@semantic-release/npm` per package, or edit the version or `CHANGELOG.md`.
- Hand-edit or commit `llms.txt` or `_agents/docs/exports/`, or write the version in prose.

## Pointers

- [`_agents/conventions.md`](_agents/conventions.md): purpose, generation rules, peers, coverage, releases.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): the same for people, with the module list.
