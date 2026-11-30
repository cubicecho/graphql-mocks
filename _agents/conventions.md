# Conventions

What has to stay true of the two packages, beyond the commands and boundaries in AGENTS.md.

## Purpose

The runtime takes a `GraphQLSchema` (or SDL string), introspects all object types, and produces a set of
interconnected mock objects where relationships are honored: `User.todos` references actual mocked `Todo`
objects, and `Todo.user` points to a `User`. Useful for tests, demos, and Storybook mocking.

The codegen plugin closes the typing loop: it generates a `SchemaTypeMap` from the schema, which you pass as
the `TTypes` parameter to `buildMocks` / `MockResult` so pools come back fully typed.

## Generation

- Each package's exports go through its own `src/index.ts`.
- Default scalar mockers: `String → faker.lorem.word()`, `Int → faker.number.int()`, etc.
- Unknown scalars fall back to `faker.lorem.word()` and emit `console.warn`.
- Custom scalar names (e.g. `CityName`, `EmailAddress`) map to semantic faker calls.
- Nullable fields have a configurable chance of being `null` (default 0).
- Every list field, scalar, enum, relationship or root, is sized by `listSize` (default 1–5), unless
  `relations` or a QA profile says otherwise.
- Circular references are resolved: back-references point to already-generated objects, not new ones.
- User scalar overrides merge over the default map (user wins).

## Peer dependencies

- **Runtime:** `graphql` and `@faker-js/faker`. Optional: `graphql-scalars` (scalar names recognized by
  convention, not imported at runtime), `@graphql-typed-document-node/core` (types only), and
  `@apollo/client`, only for the `./apollo` subpath. The root entry never imports it.
- **Codegen:** `graphql` and `@graphql-codegen/plugin-helpers`. `@graphql-codegen/visitor-plugin-common` is a
  regular dependency.
- The codegen package also builds CommonJS, because the `graphql-codegen` bin `require()`s its plugins.

## Tests

Coverage target: ≥90% lines/branches (runtime); ≥95% (codegen plugin). The thresholds CI enforces are in each
`vitest.config.ts`.

## Documentation

Each package's contract is in its `_agents/docs/` and its doc comments. `docs/getting-started.md` is the guided
path for people, and each README holds the pitch, the install, one quick start and absolute links.

## Releases

A single, repo-wide release driven by semantic-release at the root: it derives one version from `v*` tags and,
via `@semantic-release/exec`, bumps and publishes every workspace together at that version with
`npm publish --workspaces`, which runs each package's `prepack`. Do not run `@semantic-release/npm`
per-package.
