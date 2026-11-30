# Fixtures, derived fields and aliases

Pin a type's pool to literal rows with `fixtures`, compute fields from the finished object with `derive` and `deriveObject`, and expose a field under the name a fragment aliases it to with `aliases`.

On this page:

- [Order of precedence](#order-of-precedence)
- [Literal pools: `fixtures`](#literal-pools-fixtures)
- [Fields computed from the finished object](#fields-computed-from-the-finished-object)
- [Several fields from one draw: `deriveObject`](#several-fields-from-one-draw-deriveobject)
- [Aliased fields](#aliased-fields)

## Order of precedence

For one field, from weakest to strongest: the generator, `fieldOverrides`, `fixtures`, `overrides`, `deriveObject`, `derive`. Relationships are wired after the scalars, then count fields are synced, then the derives run, then `aliases` copy the finished value.

## Literal pools: `fixtures`

For a small closed type, the pool *is* the list you write:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  fixtures: {
    Currency: [
      { id: 'usd', code: 'USD', symbol: '$', rate: 1 },
      { id: 'eur', code: 'EUR', symbol: '€', rate: 0.92 },
    ],
  },
});
// every Post.currency is one of these two objects
```

- A field a row leaves out is generated as usual. Rows need not agree on their fields.
- The pool is as long as the list. `count` (a number, the type's entry or `_default`) wins and cycles the rows, and a larger `relations` size raises it the same way. `qa: 'hugeLists'` doesn't.
- A pinned field ignores `nullChance`, QA values, `stableIds` and count syncing.
- A type map checks the values: `rate: 'one'` on a `Float` doesn't compile.
- An unknown type, a type with no pool, an empty list, a row that isn't an object and an unknown field each throw a `TypeError`. To empty a pool, use `count: { Currency: 0 }`.

## Fields computed from the finished object

`derive` runs after scalars, overrides, relationships and count syncing, so `self` is the whole object. Give `buildMocks` a [type map](typed-pools.md), or `self` is a `Record<string, unknown>`.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';
import { schema } from './schema.js';

const mocks = buildMocks<SchemaTypeMap>(schema, {
  derive: {
    ProductSearchResult: { totalCount: (self) => self.results.length },
    User: { fullName: (self) => `${self.firstName} ${self.lastName}` },
    StockLevel: { available: (self) => self.onHand - self.reserved },
  },
});
```

The second argument is `{ index, typeName, fieldName, faker }`. Within a type, derives run in the order written, so one may read another's result. A field the schema doesn't have warns: it lands in the pool, and no query can select it.

## Several fields from one draw: `deriveObject`

One function per type, run once per instance, whose result is merged over the object. Use it for numbers that have to agree:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  deriveObject: {
    Order: (_self, { faker }) => {
      const subtotal = faker.number.float({ min: 10, max: 500 });
      const tax = subtotal * 0.08;
      return { subtotal, tax, total: subtotal + tax };
    },
  },
});
```

It runs just before `derive` for the same type, so a `derive` reads the merged values off `self` and wins on a key both write. A key left out stays as generated. Returning nothing leaves that instance alone.

## Aliased fields

A fragment that writes `locations: addresses { city }` is typed with `locations`, which a pooled object doesn't have. Declare the copy:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema, {
  aliases: {
    User: { addresses: 'locations' },
    Post: { comments: ['replies', 'discussion'] },
  },
});
```

The key is the schema's field, and the value the extra name or names. The alias is the same reference, not a clone. An unknown type or field, an operation type, and a name the type already has each throw.
