<!-- AI agents: each package under packages/ has its own _agents/docs/ and ships an llms.txt; AGENTS.md is for work in this repo. -->

# graphql-mocks

A monorepo for the `@vantreeseba/graphql-mocks` toolkit — realistic,
graph-connected mock data from a GraphQL schema.

```js
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';

const schema = `
  type User { id: ID! name: String! todos: [Todo!]! }
  type Todo { id: ID! title: String! user: User! }
  type Query { user(id: ID!): User }
`;

const mocks = buildMocks(schema, { seed: 42, count: 10, stableIds: true });

mocks.User; // 10 User objects, and mocks.Todo[0].user is one of them: the same object, not a copy
mocks.dataForOperation(parse('{ user(id: "1") { name todos { title } } }')); // answered from the graph, shaped to the selection set
```

Relationships are wired as real object references rather than copies, so an
arbitrary operation can be answered from the pool: you write the query your
component already writes, and the selection set decides what comes back. Useful
for tests, Storybook stories, and demos.

## Documentation

| | |
|---|---|
| [How to use this library](https://github.com/cubicecho/graphql-mocks/blob/main/docs/getting-started.md) | The guided path — install, first pool, rendering a component against it, typing the pools, shaping the data |
| [Runtime pages](https://github.com/cubicecho/graphql-mocks/tree/main/packages/graphql-mocks/_agents/docs) and [llms.txt](https://cdn.jsdelivr.net/npm/@vantreeseba/graphql-mocks/llms.txt) | One page per task, every option, common mistakes, and an index of every export |
| [Codegen pages](https://github.com/cubicecho/graphql-mocks/tree/main/packages/graphql-mocks-codegen/_agents/docs) and [llms.txt](https://cdn.jsdelivr.net/npm/@vantreeseba/graphql-mocks-codegen/llms.txt) | Generating a `SchemaTypeMap` so pools come back typed without a cast |
| [CONTRIBUTING.md](https://github.com/cubicecho/graphql-mocks/blob/main/CONTRIBUTING.md) | Working on the repo itself |
| [CHANGELOG.md](https://github.com/cubicecho/graphql-mocks/blob/main/CHANGELOG.md) | Release history |

## Packages

| Package | Description |
|---|---|
| [`@vantreeseba/graphql-mocks`](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/README.md) | The runtime: generate interconnected mock objects from a `GraphQLSchema` (or SDL) using faker, and answer operations from them. |
| [`@vantreeseba/graphql-mocks-codegen`](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks-codegen/README.md) | A GraphQL Code Generator plugin that emits a `SchemaTypeMap` for typing mock pools. |

Both packages are released together at a single version.

## Contributing

```bash
npm install
npm test
```

See [CONTRIBUTING.md](https://github.com/cubicecho/graphql-mocks/blob/main/CONTRIBUTING.md) for the rest — the full command list,
the repo layout, commit conventions, the never-rebase git workflow, and how
releases happen.

## License

[MIT](https://github.com/cubicecho/graphql-mocks/blob/main/LICENSE)
