# Common mistakes

Mistakes that fail without an error, or with one that doesn't name the cause, each with its fix.

On this page:

- [Expecting arguments to select data](#expecting-arguments-to-select-data)
- [Expecting a missing id to give `null`](#expecting-a-missing-id-to-give-null)
- [Expecting `authorId` to match `author.id`](#expecting-authorid-to-match-authorid)
- [Searching every field](#searching-every-field)
- [Paging `ctx.pool` for a wrapper field](#paging-ctxpool-for-a-wrapper-field)
- [Expecting a mutation to change the pool](#expecting-a-mutation-to-change-the-pool)
- [Expecting a `data` override to run on every request](#expecting-a-data-override-to-run-on-every-request)
- [Listing a general override before a narrow one](#listing-a-general-override-before-a-narrow-one)
- [Calling `dataForOperation` twice for the same rows](#calling-dataforoperation-twice-for-the-same-rows)
- [Expecting `seed` to fix dates](#expecting-seed-to-fix-dates)
- [Serializing a pooled object](#serializing-a-pooled-object)
- [Copying a whole graph with `toPlain`](#copying-a-whole-graph-with-toplain)
- [Serializing a `BigInt`](#serializing-a-bigint)
- [A resolver at `result.data`](#a-resolver-at-resultdata)
- [Reading a mock through optional chaining](#reading-a-mock-through-optional-chaining)
- [Importing Apollo's React exports from the old path](#importing-apollos-react-exports-from-the-old-path)
- [A long list from a small pool](#a-long-list-from-a-small-pool)
- [A bare size in `relations`](#a-bare-size-in-relations)
- [`Query` in a config typed by the codegen map](#query-in-a-config-typed-by-the-codegen-map)
- [Reading siblings in an override](#reading-siblings-in-an-override)
- [Writing `'loading'` over a base parameter](#writing-loading-over-a-base-parameter)
- [Building a handler with `createRequestHandler`](#building-a-handler-with-createrequesthandler)
- [A schema from another copy of `graphql`](#a-schema-from-another-copy-of-graphql)

## Expecting arguments to select data

`user(id: "User-7")` returns any pooled user, because arguments are ignored by default.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { matchArguments: true, stableIds: true });
```

## Expecting a missing id to give `null`

With matching on, `user(id: "nope")` returns some user with its `id` replaced by `nope`, so a not-found screen never shows.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { matchArguments: { onMiss: { singular: 'empty' } } });
```

A non-null field still gets an object.

## Expecting `authorId` to match `author.id`

Only an argument named exactly like a scalar or enum field matches. `todos(userId: "User-1")` returns other users' todos. Answer the field yourself:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  argOverrides: [
    {
      match: { type: 'Query', field: 'todos' },
      data: ({ pool, args }) =>
        pool.filter((todo) => (todo.user as { id: string }).id === args.userId),
    },
  ],
});
```

## Searching every field

`users(search: "user")` matches every user: a search looks at each own string, and `__typename` and `id` (`User-0`) are among them. Name the fields with [`paginateArgs`](arg-overrides.md#search-and-page-in-a-handler-paginateargs), or pass them to `searchItems`.

## Paging `ctx.pool` for a wrapper field

In `argOverrides`, `ctx.pool` is the pool of the field's return type. For `searchPosts: PostSearchResult!` that is wrappers, and returning them as `results` fails with `Cannot return null for non-nullable field Post.id`. Page `mocks.Post`, as in [`paginateArgs`](arg-overrides.md#search-and-page-in-a-handler-paginateargs).

## Expecting a mutation to change the pool

A query after `createTodo` doesn't see the new todo: with matching on, the mutation answers with the values it was given stamped on a copy. Keep your own state and answer from it, with the memo off:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const todos: { id: string; title: string }[] = [];

const handler = buildMocks(schema).toRequestHandler({
  memoize: false,
  overrides: [
    {
      match: 'CreateTodo',
      data: ({ variables }) => {
        const todo = { id: `new-${todos.length}`, title: String(variables.title) };
        todos.push(todo);
        return { createTodo: todo };
      },
    },
    { match: 'Todos', data: () => ({ todos: [...todos] }) },
  ],
});
```

## Expecting a `data` override to run on every request

A handler remembers results by document and variables, and an override's `data` is a result. So a `data` function runs once per document and variables, and a `data` override with `once` keeps answering the same request. Pass `memoize: false` when the answer changes over time, as above.

## Listing a general override before a narrow one

The first match wins. `{ match: 'Users', data }` before `{ match: 'Users', errors, once: true }` means the error never happens. Put `once` entries and narrow matches first.

## Calling `dataForOperation` twice for the same rows

Each call draws again, so an assertion against a second call sees other rows. Use `resolveOnce`, or [`dataOf`](apollo-mocks.md#reading-a-mock-back) for the rows a mock carries.

## Expecting `seed` to fix dates

`DateTime`, `Date` and `Time` come from `faker.date.recent()`, which counts back from now, so a seeded pool has new dates on each run. Give faker a reference date:

```ts
import { Faker, base, en } from '@faker-js/faker';
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const faker = new Faker({ locale: [en, base] });
faker.setDefaultRefDate('2024-01-01T00:00:00.000Z');

const mocks = buildMocks(schema, { faker, seed: 42 });
```

`buildMatrix` and `buildQaSets` make their own faker and drop the reference date. Give them a `scalars` entry with a fixed `refDate` instead:

```ts
import { buildQaSets } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const sets = buildQaSets(schema, {
  seed: 42,
  scalars: {
    DateTime: (faker) => faker.date.recent({ refDate: '2024-01-01T00:00:00.000Z' }).toISOString(),
  },
});
```

## Serializing a pooled object

`JSON.stringify(mocks.User)` throws `Converting circular structure to JSON`, and a snapshot follows the whole graph. Use [`toPlain` or `select`](pools-and-ids.md#serializing-pooled-objects), or data from an operation.

## Copying a whole graph with `toPlain`

`toPlain` cuts cycles only, and copies an object once for each path that reaches it, so a few objects that point at each other can become megabytes. Pass `maxDepth`, or use `select`:

```ts
import { buildMocks, toPlain } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const user = toPlain(buildMocks(schema, { seed: 1 }).User?.[0], { maxDepth: 3 });
```

## Serializing a `BigInt`

The default mocker for a `BigInt` scalar returns a JavaScript `bigint`, so `JSON.stringify` of even an operation's data throws `Do not know how to serialize a BigInt`. Return a string or a number:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  scalars: { BigInt: (faker) => String(faker.number.int({ max: 1_000_000 })) },
});
```

## A resolver at `result.data`

Apollo calls `result` only when `result` itself is a function. With a function at `result.data` the mock matches and the component renders nothing. Pass the function as the data:

```ts
import { mockOperation } from '@vantreeseba/graphql-mocks';
import { UserByIdDocument } from './queries.generated.js';

mockOperation(UserByIdDocument, (variables) => ({ user: { id: variables.id, name: 'Ada' } }));
```

For mocks written by hand, run [`assertValidMocks`](validating-mocks.md) in a test.

## Reading a mock through optional chaining

`mock.result?.data?.users ?? []` turns a renamed field into an empty list. Use `dataOf(mock).users`.

## Importing Apollo's React exports from the old path

In Apollo Client 4, `ApolloProvider` is not in `@apollo/client`, and `MockedProvider` is not in `@apollo/client/testing`.

```ts
import { ApolloProvider } from '@apollo/client/react'; // 3.8 and 4
import { MockedProvider } from '@apollo/client/testing/react'; // 4; in 3, '@apollo/client/testing'
```

## A long list from a small pool

`listSize: { Query: { users: 50 } }` gives 5 users: a list holds each pooled object once, the default pool is 5, and `listSize` doesn't grow it. Set `count: { User: 50 }`, or use `relations`, which does.

## A bare size in `relations`

`relations: { User: 3 }` and `relations: { min: 1, max: 2 }` throw a `TypeError`, though `listSize` takes both: a bare object is a map of types, and a type's entry a map of fields.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

buildMocks(schema, { relations: { User: { _default: 3 }, _default: { min: 1, max: 2 } } });
```

## `Query` in a config typed by the codegen map

`buildMocks<SchemaTypeMap>(schema, { relations: { Query: … } })` doesn't compile, because the map has no root types. Intersect the one you need: [typed pools](typed-pools.md#root-fields-in-a-typed-config).

## Reading siblings in an override

An override runs while its object is half built. A total or an assembled name belongs in [`derive`](shaping-data.md#fields-computed-from-the-finished-object), and choosing related objects in [`relations`](relations-and-list-sizes.md#relations).

## Writing `'loading'` over a base parameter

In Storybook, a story that sets `graphqlMocks: 'loading'` drops the `overrides`, `target` and `build` its set shares. Use `withState(base, 'loading')`.

## Building a handler with `createRequestHandler`

It is exported, but takes the graph's internals rather than a `buildMocks` result, and a result makes it throw `Cannot read properties of undefined`. Call `mocks.toRequestHandler(options)`.

## A schema from another copy of `graphql`

`buildMocks() expects a GraphQLSchema instance or an SDL string` for something that is a schema means two copies of `graphql` are loaded. Pass SDL, or keep one copy. In Vitest:

```ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  resolve: { dedupe: ['graphql'] },
  test: { server: { deps: { inline: ['graphql'] } } },
});
```
