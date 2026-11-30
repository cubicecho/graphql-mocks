# Scalars and field overrides

Control how a scalar is generated everywhere with `scalars`, one field of one type with `overrides`, and a field name on every type with `fieldOverrides`.

On this page:

- [Custom scalars](#custom-scalars)
- [Scalars from faker paths](#scalars-from-faker-paths)
- [One field: `overrides`](#one-field-overrides)
- [A field name on every type: `fieldOverrides`](#a-field-name-on-every-type-fieldoverrides)

## Custom scalars

A `scalars` entry is merged over the built-in map and wins. Built in are the five GraphQL scalars and many `graphql-scalars` names (`DateTime`, `EmailAddress`, `URL`, `CityName`, `JSON`…). An unknown scalar falls back to `faker.lorem.word()` with a warning.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  scalars: {
    DateTime: (faker) => faker.date.recent().toISOString(),
    CityName: (faker) => faker.location.city(),
    Rating: (faker) => faker.number.int({ min: 1, max: 5 }),
  },
});
```

Use the faker you are handed rather than an imported one, so `seed` covers the value. Pass `faker` in the options to choose a locale.

## Scalars from faker paths

```ts
import { buildMocks, buildScalarsFromPaths, scalarFromPath } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

buildMocks(schema, {
  scalars: {
    EmailAddress: scalarFromPath('internet.email'),
    Slug: scalarFromPath('lorem.slug', { args: [2] }), // faker.lorem.slug(2)
    UnitSymbol: scalarFromPath('science.unit', { pick: 'symbol' }), // takes { name, symbol }.symbol
  },
});

buildMocks(schema, {
  scalars: buildScalarsFromPaths({
    EmailAddress: 'internet.email',
    Slug: { path: 'lorem.slug', args: [2] },
  }),
});
```

- The path is checked by TypeScript, and an unresolvable one throws a `TypeError` from `scalarFromPath` itself.
- The value is what faker returns, not a string copy of it.
- `pick` accepts only the keys of an object result. In `buildScalarsFromPaths`, which also takes a list of `{ name, path, args, pick }`, `pick` is a plain string checked when the value is generated.

## One field: `overrides`

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  overrides: {
    User: {
      name: () => 'Alice',
      loginCount: (faker, { index }) => (index === 0 ? 0 : faker.number.int(500)),
    },
  },
});
```

The context is `{ index, typeName, fieldName }`, and `index` is the instance's place in its pool. An override runs while its object is half built, so it can't see sibling fields or other pools. Use [`derive`](shaping-data.md#fields-computed-from-the-finished-object) or [`relations`](relations-and-list-sizes.md) for those.

## A field name on every type: `fieldOverrides`

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  fieldOverrides: {
    slug: (faker) => faker.lorem.slug(3),
    '/Url$/': (faker) => faker.image.url(), // a key wrapped in slashes is a regular expression
  },
  overrides: { Post: { imageUrl: () => '/static/post.png' } }, // wins for this type
});
```

- A type-keyed `overrides` entry or a fixture wins, then an exact name, then patterns in order.
- It fires on relationship fields too, and `relations` then leaves the field alone.
- A key that matches no field on any pooled type warns. Root fields have no pool, so shape them with `relations` or [`argOverrides`](arg-overrides.md).
- Keys are not checked against a type map.
