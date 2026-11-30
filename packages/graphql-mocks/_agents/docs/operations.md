# Answer an operation from the graph

Run a query or mutation against the pools with `dataForOperation` or `resolveOnce`, and use the pools as mock resolvers on a server.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { seed: 1, stableIds: true });

const data = mocks.dataForOperation<{ user: { id: string; posts: { title: string }[] } }>(
  parse('query UserById($id: ID!) { user(id: $id) { id posts { title } } }'),
);
```

- A root field is drawn from the pool of its return type. Nested fields follow the references already wired.
- Lists, fragments, interfaces and unions all work. A `TypedDocumentNode` types the result.
- Required variables you leave out are filled with placeholders so execution can run.
- Variables and arguments select nothing until `matchArguments` is on: see [argument matching](argument-matching.md). Pass them as `dataForOperation(doc, { id: 'User-2' }, true)` to turn it on for one call.
- A document with GraphQL errors logs a warning and returns whatever data there is.
- A mutation resolves like a query and never writes to the pool.

## `dataForOperation` draws again every time

Two identical calls return different rows, and lists of different lengths. `resolveOnce` is the same call remembered on the graph, for reading *the* rows a document stands for:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { seed: 1 });
const UsersQuery = parse('query Users { users { id name } }');

const first = mocks.resolveOnce(UsersQuery);
const second = mocks.resolveOnce(UsersQuery); // the same object
```

The memo is keyed by the document object (a fresh `parse` of the same text is another document), the variables and `matchArguments`. To read the rows a mock hands Apollo, use [`dataOf`](apollo-mocks.md#reading-a-mock-back) instead.

## Mock resolvers for a server

`toResolvers()` gives `{ User: () => <random pooled user>, … }`, the shape `addMocksToSchema` from `@graphql-tools/mock` takes as `mocks`.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const resolvers = buildMocks(schema).toResolvers();
resolvers.User?.(); // a random pooled user
```
