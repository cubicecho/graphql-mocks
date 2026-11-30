# QA mode

Generate data that breaks layouts: empty or very long text, empty or huge lists, nulls, boundary numbers and extreme dates, with the `qa` option or one pool per preset from `buildQaSets`.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

buildMocks(schema, { seed: 42, qa: 'longText' }); // a preset
buildMocks(schema, { qa: { text: 'unicode', lists: 'huge', listSize: 30, nulls: 'mixed' } });
buildMocks(schema, { qa: false }); // off, for a preset that comes from a variable
```

| Dimension | Values |
|---|---|
| `text` | `empty`, `whitespace`, `long`, `unicode`, `injection` |
| `lists` | `empty`, `single`, `huge` (`listSize` items, 100 by default) |
| `nulls` | `none`, `all`, `mixed` (half). Replaces `nullChance` |
| `numbers` | `zero`, `negative`, `boundary` |
| `dates` | `epoch`, `farPast`, `farFuture`, `mixed` |

The presets each set one dimension: `emptyText`, `whitespaceText`, `longText`, `unicodeText`, `injectionText`, `emptyLists`, `singleItemLists`, `hugeLists`, `allNulls`, `mixedNulls`, `zeroNumbers`, `negativeNumbers`, `boundaryNumbers` and `extremeDates`. `kitchenSink` combines long text, huge lists, mixed nulls, boundary numbers and mixed dates. `QA_PROFILES` and `QA_PROFILE_NAMES` export them.

## One pool per preset

```ts
import { buildQaSets } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const sets = buildQaSets(schema, { seed: 42, profiles: ['emptyText', 'longText', 'emptyLists'] });

for (const { name, qa, mocks } of sets) {
  console.log(name, qa, mocks.User?.length);
}
```

Leave `profiles` out for every preset. Each set has its own faker seeded from `seed`, so dropping a preset doesn't change the others. It takes the same options as `buildMocks`, and a `faker` there contributes its locale data only.

## Rules

- `scalars`, `overrides` and `fixtures` win, so a pinned field stays pinned.
- `ID` is left alone.
- Values stay serializable by the built-in scalars (`Int` stays within 32 bits), but custom scalar rules are broken on purpose, such as a negative `UnsignedInt`.
- A `lists` profile also sizes root lists. A `listSize` entry that names a type or field beats it, and so does `relations`.
- `lists: 'huge'` raises the default `count` to match. An explicit `count` caps the lists.
- An emptied list stays empty under [argument matching](argument-matching.md): paging doesn't refill it from the pool. To empty a type everywhere, use `count: { Product: 0 }`.
- Scalar and enum lists may repeat values: `uniqueLists` is off unless you set it.
- An unknown preset name warns and turns QA mode off.

## Counts under a `lists` profile

With a `lists` profile, a count scalar is set to the length of the list it counts, so an emptied list doesn't report a total of 315. The pairing is the same as [`countFields`](relations-and-list-sizes.md#countfields). Add a pair the names miss, or turn it off:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

buildMocks(schema, {
  qa: { lists: 'empty', countFields: { ProductSearchResult: { totalCount: 'results' } } },
});
buildMocks(schema, { qa: { lists: 'empty', syncCounts: false } });
```
