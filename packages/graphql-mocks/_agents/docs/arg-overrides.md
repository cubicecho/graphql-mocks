# Answer one field by its arguments

Use `argOverrides` to answer a single field, at any depth, by its argument values while the rest of the operation resolves from the graph, and `paginateArgs`, `paginate` and `searchItems` to search and page inside one.

On this page:

- [`argOverrides`](#argoverrides)
- [Search and page in a handler: `paginateArgs`](#search-and-page-in-a-handler-paginateargs)
- [A total on every row](#a-total-on-every-row)
- [`paginate` and `searchItems`](#paginate-and-searchitems)

## `argOverrides`

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  argOverrides: [
    {
      match: { field: 'items', args: { where: 'LOW_STOCK' } },
      data: [{ __typename: 'Item', id: 'low-1', sku: 'LOW-1' }],
    },
    { match: { type: 'Query', field: 'users' }, data: ({ pool }) => pool.slice(0, 2) },
  ],
});
```

- The first match wins. It applies whether or not `matchArguments` is on.
- `field` is the schema's name, never the alias. `type` narrows to one parent type.
- `args` must all be present and equal. `predicate: (args) => boolean` replaces it.
- `data` is a value, or a function of `{ typeName, fieldName, args, pool, isList, faker }`. `pool` belongs to the field's own return type: the wrappers, for a field that returns `{ results, totalCount }`.
- Give a row `__typename` when the field's type is an interface or union.

To replace a whole operation instead, use a [handler override](request-handler.md#overrides).

## Search and page in a handler: `paginateArgs`

```ts
import { type MockResult, buildMocks, paginateArgs } from '@vantreeseba/graphql-mocks';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';
import { schema } from './schema.js';

const mocks: MockResult<SchemaTypeMap> = buildMocks<SchemaTypeMap>(schema, {
  count: { Post: 40 },
  argOverrides: [
    {
      match: { type: 'Query', field: 'searchPosts' }, // returns { results, totalCount }
      data: (ctx) => {
        // ctx.pool holds wrappers here, so page the posts themselves
        const { items, matchedCount } = paginateArgs(mocks.Post, ctx, {
          searchFields: ['title', 'author.name'],
          defaultLimit: 25,
        });
        return { results: items, totalCount: matchedCount };
      },
    },
  ],
});
```

Annotate `mocks`, because its own options refer to it. For a field that returns a plain list, `ctx.pool` is the rows.

It returns `{ items, matchedCount, totalCount, skip, limit, search }`: the page, how many the search left, how many there were, and the values used.

- It reads the same argument names as [argument matching](argument-matching.md), exported as `DEFAULT_OFFSET_ARGS`, `DEFAULT_LIMIT_ARGS` and `DEFAULT_SEARCH_ARGS`. Override them with `offsetArgs`, `limitArgs` and `searchArgs`.
- Names one level inside an input object are found too, unless `flattenInputs: false`. An outer name wins.
- With no page size and no `defaultLimit`, the result is unpaged. A null or wrongly typed argument reads as absent.
- The second argument is the override's context, or any `{ args }`.

## A total on every row

For a field that returns a bare list and repeats the total on each row, `totalField` stamps `matchedCount` onto shallow copies of the rows:

```ts
import { buildMocks, paginateArgs } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  argOverrides: [
    {
      match: { type: 'Query', field: 'orderCounts' },
      data: (ctx) =>
        paginateArgs(ctx.pool, ctx, { searchFields: ['status'], totalField: 'totalCount' }).items,
    },
  ],
});
```

## `paginate` and `searchItems`

```ts
import { buildMocks, paginate, searchItems } from '@vantreeseba/graphql-mocks';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';
import { schema } from './schema.js';

const mocks = buildMocks<SchemaTypeMap>(schema, { count: 30 });

paginate(mocks.User, { skip: 10, limit: 5 }); // also offset, first, take
searchItems(mocks.Post, 'ana', ['title', 'author.name', 'comments.text']);
searchItems(mocks.Post, 'ana', [(post) => post.author.email]);
```

Absent or null arguments change nothing. A search field is a key, a dotted path (which steps through lists, and treats a missing link as no match) or a function. With no fields, every own string is searched, including `__typename` and `id`, so name the fields.
