# Relations, list sizes and counts

Choose which objects a relationship field holds and how many with `relations`, size any list with `listSize`, allow repeats with `uniqueLists`, and make `totalCount` agree with its list with `countFields`.

On this page:

- [Which option](#which-option)
- [`relations`](#relations)
- [Drawing from part of a pool](#drawing-from-part-of-a-pool)
- [Back-references](#back-references)
- [`listSize`](#listsize)
- [`uniqueLists`](#uniquelists)
- [`countFields`](#countfields)

## Which option

| | `relations` | `listSize` |
|---|---|---|
| Reaches | relationship fields and root fields | every list: scalar, enum, relationship, root |
| Grows a pool to fit | yes, unless `count` is set | no |
| A bare `{ min, max }` at the top level | an error: a bare object is a map of types | a size for every list |

For one relationship list, a `relations` entry beats a `listSize` entry that names the type or field, which beats a QA `lists` profile, which beats a catch-all `listSize`. `overrides` beats them all.

## `relations`

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  relations: {
    User: { todos: 0, posts: { min: 1, max: 2 } },
    Post: { comments: 'all', author: ({ pool }) => pool[0] },
    Query: { users: 3 }, // root fields, through the operation type
    _default: { min: 1, max: 5 }, // everything else
  },
});
```

A spec is a number, `{ min, max }`, `null` (empty the field), `'all'` (the whole target pool), `{ size, where }`, or a function returning the value. The function gets `{ pool, faker, index, instance, typeName, fieldName, isList }`: `pool` is the target type's pool, and `instance` the owner with its scalars so far. Return an array when `isList`.

Lookup is `[type][field]`, then `[type]._default`, then `_default`, then the flat form (`relations: 0`, `relations: 'all'`).

- A spec beats `nullChance`.
- Lists hold each pooled object once. Pools grow to fit a size, and an explicit `count` caps it with a warning.
- An unknown type or field, a scalar field, a type entry that isn't a map, or emptying a non-null singular field throws a `TypeError`. A negative, fractional or inverted size throws a `RangeError`. A catch-all that would empty a non-null singular field leaves it filled.
- With a type map, keys are checked, and the codegen map has no `Query`: see [typed pools](typed-pools.md#root-fields-in-a-typed-config).

## Drawing from part of a pool

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';
import { schema } from './schema.js';

const mocks = buildMocks<SchemaTypeMap>(schema, {
  count: { User: 30 },
  relations: {
    Team: { members: { size: { min: 2, max: 4 }, where: (user) => user.isActive } },
    Post: { author: { where: (user) => user.role === 'AUTHOR' } }, // sized as usual
  },
});
```

- A predicate that matches nothing throws. Where "none" is an answer, use a function.
- A singular field cycles by the owner's index, so assignments are stable and spread out.
- On a root field, `where` narrows the pool the field serves, before argument matching and paging.
- Declared away from the config, the predicate is a `RelationPredicate<User>`.

## Back-references

Wiring is one way: `user.todos[0].user` is usually some other user. `relations: { _reciprocal: true }` writes each reference back into its inverse field, where exactly one field has the owner's type, and warns where that isn't so. A todo in two users' lists keeps the last one. `_reciprocal: 'hidden'` makes those back-references non-enumerable.

## `listSize`

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

buildMocks(schema, { listSize: { min: 2, max: 4 } }); // every list
buildMocks(schema, {
  count: { User: 50 },
  listSize: {
    Post: { tags: 2, colours: { min: 1, max: 2 }, _default: 4 },
    Query: { users: 30 }, // needs the larger count
    _default: { min: 1, max: 5 },
  },
});
```

The default is 1 to 5 for every list, scalar and enum lists included. An unknown type or field, or a field that isn't a list, throws a `TypeError`.

## `uniqueLists`

Generated scalar and enum lists hold distinct values, and come back short rather than repeat: a list of a three-value enum has at most three entries, and a scalar slot gives up after twelve repeats. Ask for repeats back globally or per field:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

buildMocks(schema, { uniqueLists: false });
buildMocks(schema, { uniqueLists: { Post: { tags: false }, Order: false } });
```

Under `qa` it is off by default, because the QA values are few.

## `countFields`

A wrapper's `totalCount` is random until it is paired with its list. `countFields: true` sizes the list to its whole pool and sets the count to its length:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

buildMocks(schema, { count: { _default: 40 }, countFields: true });
// ProductSearchResult.results: all 40 products; totalCount: 40

buildMocks(schema, { countFields: { ProductSearchResult: { totalCount: 'results' } } }); // named pairs
```

- Only integer scalars pair. `postCount`, `numberOfPosts` and `totalPosts` pair with `posts`. A name that points nowhere (`total`, `count`, `totalCount`, `resultCount`…) pairs with the type's only list, or warns when there are several. A name that points at a list the type lacks is left alone.
- A map adds pairs to the ones found by name, and turns the pass on.
- A `relations` size for the list, an `overrides` entry or fixture for the count, and a `derive` for it all win.
- With `matchArguments`, a filter on a wrapper field sets the paired count to what the filter left, before paging. A count beside a plain list field keeps the wired length.
- Under a QA `lists` profile the profile sizes the lists and this only syncs the counts. `countFields: false` turns syncing off there too.
