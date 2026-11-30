<!-- AI agents: read llms.txt and _agents/docs/ for the full, version-matched API. -->

# @vantreeseba/graphql-mocks

Generate realistic, graph-connected mock data from a GraphQL schema, using
[faker](https://fakerjs.dev).

Relationships are real object references: `todo.user` is one of the objects in `mocks.User`, not a copy. Because
the data is a graph rather than a pile of fixtures, any query can be answered from it. You write the query your
component already writes, and its selection set decides what comes back. Use it for tests, Storybook stories
and demos.

## Install

```bash
npm install --save-dev @vantreeseba/graphql-mocks graphql @faker-js/faker
```

`@apollo/client` is optional, and only for the `@vantreeseba/graphql-mocks/apollo` entry.

## Quick start

Save it as `quick-start.mjs` and run `node quick-start.mjs`.

```js
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';

const schema = `
  type User { id: ID! name: String! todos: [Todo!]! }
  type Todo { id: ID! title: String! user: User! }
  type Query { user(id: ID!): User users: [User!]! }
`;

const mocks = buildMocks(schema, { seed: 42, count: 10, stableIds: true, matchArguments: true });

console.log(mocks.User.length); // 10
console.log(mocks.User.includes(mocks.Todo[0].user)); // true: wired, not copied

const query = parse('{ user(id: "User-2") { id name todos { title } } }');
console.log(mocks.dataForOperation(query)); // shaped to the selection set
```

From there: `mocks.toRequestHandler()` answers every operation, `createMockClient(mocks)` is a whole Apollo
client, `buildMocks(schema, { qa: 'longText' })` generates the data that breaks layouts, and
[`@vantreeseba/graphql-mocks-codegen`](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks-codegen/README.md)
types the pools.

## Documentation

Start with [How to use this library](https://github.com/cubicecho/graphql-mocks/blob/main/docs/getting-started.md), the guided path. Then, one page per task:

- [Install and build a pool](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/01-install.md), and [every option](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/options.md)
- Reading: [pools and ids](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/pools-and-ids.md), [operations](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/operations.md), [typed pools](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/typed-pools.md)
- Shaping: [scalars and overrides](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/scalars-and-overrides.md), [fixtures and derived fields](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/shaping-data.md), [relations and list sizes](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/relations-and-list-sizes.md), [scenarios](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/scenarios.md), [QA mode](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/qa-mode.md)
- Arguments: [argument matching](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/argument-matching.md), [answering one field](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/arg-overrides.md)
- Serving: [request handler](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/request-handler.md), [Apollo client](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/apollo-client.md), [`MockedProvider` mocks](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/apollo-mocks.md), [Storybook](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/storybook.md), [validating mocks](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/validating-mocks.md)
- [Common mistakes](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/_agents/docs/common-mistakes.md)
- [Every export](https://cdn.jsdelivr.net/npm/@vantreeseba/graphql-mocks/llms.txt), as `llms.txt`
- [Changelog](https://github.com/cubicecho/graphql-mocks/blob/main/CHANGELOG.md)

## License

[MIT](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/LICENSE)
