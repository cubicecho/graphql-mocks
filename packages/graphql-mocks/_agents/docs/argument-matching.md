# Argument matching

Turn on `matchArguments` so that field arguments select pooled data: equality, search and paging, through input objects, wrapper types and Relay connections.

On this page:

- [What is matched](#what-is-matched)
- [Options](#options)
- [When nothing matches](#when-nothing-matches)
- [Input objects](#input-objects)
- [Wrapper and connection types](#wrapper-and-connection-types)
- [Arguments nothing can interpret](#arguments-nothing-can-interpret)

## What is matched

Off by default: without it, `user(id: "abc")` is a random user. Set it on `buildMocks`, on a handler, or on one call.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { matchArguments: true, stableIds: true, count: 20 });

mocks.dataForOperation(parse('{ user(id: "User-2") { id name } }')); // that user
mocks.dataForOperation(parse('{ users(skip: 10, limit: 5) { id } }')); // the 11th to 15th
mocks.dataForOperation(parse('{ posts(titleContains: "a") { id title } }'));
```

| Kind | Matches |
|---|---|
| Equality | an argument named exactly like a scalar or enum field of the return type. `ids: [ID!]` also matches `id`, as a set |
| Search | `search`, `query`, `q`, `filter`, `searchTerm` or `term`, a case-insensitive substring of any own string; `<field>Contains` or `<field>_contains` on a `String` field |
| Paging | `skip` or `offset`, with `limit`, `first` or `take`, on a list. No cursors |

Names are matched exactly: no `authorId` to `author.id`, and no snake or camel case bridging. Nested lists (`user { posts(first: 2) }`) are matched too, within the rows already wired.

A variable you don't supply is ignored, even a required one the library fills in, so `mocks.mockOperation(UserByIdQuery)` with no variables still gives a random user. A variable you pass, a literal and a default count.

Paging reads the whole pool in order, so set `count` to at least the pages you need.

## Options

Each is on or defaulted as shown. `true` takes them all.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

buildMocks(schema, {
  matchArguments: {
    equality: true,
    search: true,
    paging: true,
    nested: true, // arguments below the root
    offsetArgs: ['skip', 'offset'],
    limitArgs: ['limit', 'first', 'take'],
    searchArgs: ['search', 'query', 'q', 'filter', 'searchTerm', 'term'],
    ignoreArgs: [], // names never interpreted, nested ones too
    flattenInputs: true, // look inside input objects
    flattenDepth: 1,
    onMiss: { singular: 'fallback', list: 'empty' },
    echoOnMiss: true,
    partition: true,
    unwrap: true, // apply arguments to the list inside a wrapper
    listPath: { ProductSearchResult: 'results' }, // or one name for every wrapper
  },
});
```

## When nothing matches

- A list is `[]`. `onMiss: { list: 'fallback' }` draws as if unfiltered.
- A nullable singular field falls back to a random pooled object, and `echoOnMiss` stamps the arguments you stated onto a copy of it. So `user(id: "nope")` answers with some user whose `id` reads `nope`. `onMiss: { singular: 'empty' }` gives `null` instead, and `echoOnMiss: false` leaves the object alone.
- A non-null singular field always falls back.
- A page past the end is `[]`.

The same echo is what makes a mutation answer with what it was given:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { matchArguments: true, seed: 1 });

mocks.dataForOperation(
  parse('mutation { createTodo(input: { title: "Ship it", priority: HIGH }) { id title priority } }'),
);
// { createTodo: { id, title: 'Ship it', priority: 'HIGH' } }
```

The pooled object is never changed.

## Input objects

Input objects are flattened one level, and their fields matched under their own names:

| Argument | Read as |
|---|---|
| `where: { id: "Account-2" }` | `id` equals |
| `where: { id: { equals: "Account-2" } }` (also `eq`, `is`, `_eq`) | `id` equals |
| `where: { id: { in: ["a", "b"] } }` (also `_in`) | `id` is one of |
| `data: { name: "Acme", tier: 2 }` | both equal |

Other operators (`gte`, `contains`, `not`) are not interpreted. At the default depth, `where: { owner: { id } }` isn't read, because that `id` is the owner's. Raise `flattenDepth` to read it as `id`.

## Wrapper and connection types

For a field returning an object with a list in it, the arguments apply to that list's type, and a copy of the wrapper comes back with the list replaced:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { matchArguments: true, count: 40, countFields: true });

mocks.dataForOperation(parse('{ products(skip: 10, take: 5) { results { id } totalCount } }'));
// the 11th to 15th products, and totalCount 40
```

- The list is the one `listPath` names, else a Relay `edges`, else the only list of objects. With two candidates nothing is guessed, and a list of scalars doesn't count.
- Relay edges are rebuilt around the matched nodes, and the `pageInfo` fields the type has are updated.
- An argument that names a field of the wrapper itself (`warehouse(id:)`) is about the wrapper.
- A wrapper whose list is empty stays empty.
- `totalCount` is random unless [`countFields`](relations-and-list-sizes.md#countfields) pairs it.

## Arguments nothing can interpret

With `partition`, an argument no rule covers picks which window of the pool the field draws from. Three aliases of `items(where: …)` with different enum values then show different rows, the same ones each time. The rows don't mean what the value says: only [`argOverrides`](arg-overrides.md) can do that.
