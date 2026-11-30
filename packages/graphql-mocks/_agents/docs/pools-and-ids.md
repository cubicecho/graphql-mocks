# Pools, ids and reading pooled objects

Read the pools `buildMocks` returns: look objects up by id or index, give them stable ids, resolve interfaces and unions, and serialize objects that point back at each other.

On this page:

- [Looking objects up](#looking-objects-up)
- [Stable ids](#stable-ids)
- [`__typename`](#__typename)
- [Interfaces and unions](#interfaces-and-unions)
- [Serializing pooled objects](#serializing-pooled-objects)

## Looking objects up

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import type { User } from './__generated__/graphql.js';
import { schema } from './schema.js';

const mocks = buildMocks<{ User: User }>(schema, { seed: 1, stableIds: true });

mocks.ids('User'); // ['User-0', 'User-1', …] in generation order
mocks.at('User', 0); // the first one, or undefined
mocks.byId('User', 'User-2'); // compared as strings, or undefined
mocks.find('User', (user) => user.name.startsWith('a')); // or undefined
mocks.byIdOrIndex('User', 'User-2'); // an id, else a whole index in range, else element 0
mocks.find<{ title: string }>('Todo', (todo) => todo.title !== ''); // a type outside the map
```

- `byIdOrIndex` never returns `undefined`, and throws a `RangeError` on an empty pool. Use `byId` or `at` where "no such item" is an answer.
- `ids` is a `string[]` without a type map. Items with no id are skipped.
- Pools are `unknown[]` without a type map: see [typed pools](typed-pools.md).

## Stable ids

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

buildMocks(schema, { stableIds: true });
// User.id -> 'User-0'; PaymentMethod.paymentMethodId -> 'PaymentMethod-paymentMethodId-0'

buildMocks(schema, { stableIds: ['code'] }); // also `code`, on every type
buildMocks(schema, { stableIds: { Currency: ['code'], _default: [] } }); // also Currency.code only
```

- The fields covered are `id` in any casing and any name ending in `Id` or `ID`, plus the ones you list.
- Exactly `id` becomes `<Type>-<index>`. Any other field becomes `<Type>-<field>-<index>`, so two identifiers on one object never share a value.
- Apart from `id`, only a singular scalar that holds a string is replaced. An `Int`, an enum or a list is left as generated.
- An `overrides` entry or a fixture that names the field wins.
- `idPrefix: 'a-'` gives `a-User-0`, for two pools in one cache.

## `__typename`

Every pooled object carries `__typename`, which the Apollo cache and abstract types need. `addTypename: false` leaves it out, and then an interface or union field in an operation resolves to an error.

## Interfaces and unions

An abstract field on a pooled object needs `resolveType`, which names the concrete type to draw from. Without it the field is `null` and a warning names it.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  resolveType: (abstractType) => (abstractType === 'SearchResult' ? 'Post' : 'User'),
});
```

A root field of an abstract type (`search: [SearchResult!]!`) needs no `resolveType`: it draws from every concrete type's pool.

## Serializing pooled objects

Pooled objects form a graph, so `post.author.posts` can lead back to the same post. `JSON.stringify` throws on that (`Converting circular structure to JSON`), and any other generic walk needs a cycle guard. Two exports are the guard:

```ts
import { buildMocks, select, toPlain } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { seed: 1 });

JSON.stringify(toPlain(mocks.User?.[0], { maxDepth: 3 }));
select(mocks.User?.[0], parse('fragment UserRow on User { id name }')); // { id, name }
```

`toPlain(value, options)` deep-copies and cuts a reference that points back into the path being copied:

- `onCycle: 'stub'` (the default) leaves `{ __typename, id }`, `'null'` leaves `null`, `'omit'` drops the property (a list entry still becomes `null`).
- `maxDepth` cuts at a depth with the same rule. Set it: by default only cycles are cut, and an object reachable by many paths is copied for each, so the result can grow to megabytes.
- The result is typed as the input, so widen it yourself where a cut changes the shape.

`select(value, document, options)` takes the fields a query, mutation or fragment asks for, under its aliases, so it can't cycle. Pass `schema` when a fragment's condition is an interface or union, and `operationName` to choose an operation. `@skip` and `@include` are not evaluated. A `TypedDocumentNode` types the result.

Data from `dataForOperation`, a handler or a mock is already free of cycles.
