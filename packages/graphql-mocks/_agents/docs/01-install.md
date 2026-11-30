# Install and build a pool

Install the package and its peers, turn a schema into a graph of mock objects with `buildMocks`, and answer a query from it.

```sh
npm install --save-dev @vantreeseba/graphql-mocks graphql @faker-js/faker
```

The package is ESM only. Optional peers, each needed for one thing:

| Peer | Needed for |
|---|---|
| `@apollo/client` | the `@vantreeseba/graphql-mocks/apollo` entry. The root entry never imports it |
| `@graphql-typed-document-node/core` | result and variable types from a `TypedDocumentNode`. Apollo Client and GraphQL Code Generator already bring it |
| `graphql-scalars` | nothing at runtime. Its scalar names are recognized by name |

## The graph

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';

const mocks = buildMocks(
  `
  type User { id: ID! name: String! todos: [Todo!]! }
  type Todo { id: ID! title: String! user: User! }
  type Query { user(id: ID!): User users: [User!]! }
  `,
  { seed: 42, count: { User: 10, Todo: 50, _default: 5 }, stableIds: true },
);

mocks.User; // 10 objects, ids 'User-0' to 'User-9'
mocks.Todo; // 50 objects; each `user` is one of the objects in mocks.User, not a copy

const data = mocks.dataForOperation(parse('{ users { id name todos { title } } }'));
// { users: [{ id, name, todos: [{ title }] }] }, exactly the fields selected
```

The first argument is a `GraphQLSchema` or an SDL string. Every object type except `Query`, `Mutation` and `Subscription` gets a pool under its own name on the result.

- `count` is how many of each type, 5 by default.
- `seed` makes the draws reproducible, including those your own `scalars` and `overrides` functions make with the faker they are handed. Dates need one more step: see [common mistakes](common-mistakes.md#expecting-seed-to-fix-dates).
- `stableIds` replaces random ids with `User-0`, `User-1`. See [pools and ids](pools-and-ids.md).
- `nullChance: 0.1` makes a nullable field `null` one time in ten. The default is 0, so nothing is null.

## Where next

- Read the pools: [pools and ids](pools-and-ids.md), and type them with [typed pools](typed-pools.md).
- Answer operations: [directly](operations.md), through [a request handler](request-handler.md), [an Apollo client](apollo-client.md) or [`MockedProvider` mocks](apollo-mocks.md).
- Shape the data: [scalars and overrides](scalars-and-overrides.md), [fixtures and derived fields](shaping-data.md), [relations and list sizes](relations-and-list-sizes.md), [scenarios](scenarios.md), [QA mode](qa-mode.md).
- Every option, with the page that covers it: [options](options.md).
