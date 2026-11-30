# Scenarios and the test matrix

Name partial `buildMocks` configs with `defineScenarios`, layer them with `scenario` or `composeScenarios`, and cross them with QA presets with `buildMatrix`.

```ts
import { buildMocks, composeScenarios, defineScenarios } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

export const scenarios = defineScenarios({
  newUser: {
    description: 'signed up, has done nothing yet',
    count: { User: 1 },
    relations: { User: { todos: null, posts: null } },
  },
  powerUser: { relations: { User: { todos: 200 } } },
  manyPosts: { count: { Post: 60 } },
});

buildMocks(schema, { scenario: scenarios.newUser, seed: 42 });
buildMocks(schema, { scenario: [scenarios.powerUser, scenarios.manyPosts], seed: 42 });

const busy = composeScenarios(scenarios.powerUser, scenarios.manyPosts); // an ordinary scenario
```

A scenario takes every option except `faker`, `seed` and `scenario`. Layers apply left to right, and the options beside `scenario` apply last.

- `count`, `scalars`, `fieldOverrides`, `deriveObject` and `fixtures` merge one level deep, so a later layer's fixture list replaces that type's whole list.
- `overrides`, `derive`, `relations`, `countFields`, `aliases`, `listSize` and `uniqueLists` merge per type, then per field. `qa` merges per dimension.
- Everything else is last one wins.
- A `scalars` entry outranks a QA value for that scalar whichever layer each came from. A later `qa` layer that loses this way warns.

## Checking names against a type map

`defineScenarios` can't infer the scenarios while you supply the map, so the map goes in a first, empty call:

```ts
import { composeScenarios, defineScenarios } from '@vantreeseba/graphql-mocks';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';

export const scenarios = defineScenarios<SchemaTypeMap>()({
  newUser: { count: { User: 1 }, relations: { User: { todos: null } } },
  quiet: { relations: { Post: { comments: 0 } } },
});

export const quietNewUser = composeScenarios<SchemaTypeMap>(scenarios.newUser, scenarios.quiet);
```

## `buildMatrix`

One pool per scenario and QA preset, for a row of stories or a `test.each`:

```ts
import { buildMatrix, defineScenarios } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const cells = buildMatrix(schema, {
  scenarios: defineScenarios({ newUser: { relations: { User: { todos: null } } } }),
  qaPresets: [false, 'longText', 'hugeLists'],
  seed: 42,
  stableIds: true,
});

cells.map((cell) => cell.name); // ['newUser × noQa', 'newUser × longText', 'newUser × hugeLists']
cells[0]?.mocks; // a buildMocks result; `options` is what it was built from
```

- Either axis may be left out. `qaPresets` also takes a map (`{ baseline: false, huge: { lists: 'huge' } }`) to name the cells, and `qa` is merged under each preset.
- Each cell has its own faker seeded from `seed`, so it doesn't depend on which other cells were built. `seedPerCell: true` varies it, or a function returns each cell's seed.
- A `faker` you pass contributes its locale data only.
- With `stableIds`, ids are prefixed with a slug of the cell's name (`newuser-longtext-User-0`) unless you set `idPrefix` or there is one cell.

[`buildQaSets`](qa-mode.md#one-pool-per-preset) is the QA axis alone.
