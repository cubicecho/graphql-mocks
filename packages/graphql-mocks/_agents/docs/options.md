# Options

Every `buildMocks` option with its default and the page that covers it.

| Option | Default | Does |
|---|---|---|
| `count` | `5` | objects per type: a number, or `{ [type]: n, _default: n }` |
| `seed` | none | seeds the faker. Fixes every draw but [dates](common-mistakes.md#expecting-seed-to-fix-dates) |
| `faker` | the shared default | a faker instance, for a locale or a fixed reference date. `seed` is applied to it |
| `nullChance` | `0` | probability that a nullable field is `null` |
| `addTypename` | `true` | [`__typename`](pools-and-ids.md#__typename) on every object |
| `stableIds` | `false` | [readable identifiers](pools-and-ids.md#stable-ids): `true`, a list of extra names, or a map of them |
| `idPrefix` | `''` | prefix for stable ids |
| `resolveType` | none | [concrete type](pools-and-ids.md#interfaces-and-unions) for an interface or union field |
| `scalars` | none | [how a scalar is generated](scalars-and-overrides.md#custom-scalars), merged over the defaults |
| `overrides` | none | [one field of one type](scalars-and-overrides.md#one-field-overrides) |
| `fieldOverrides` | none | [a field name on every type](scalars-and-overrides.md#a-field-name-on-every-type-fieldoverrides) |
| `fixtures` | none | [a pool as literal rows](shaping-data.md#literal-pools-fixtures) |
| `derive` | none | [a field from the finished object](shaping-data.md#fields-computed-from-the-finished-object) |
| `deriveObject` | none | [several fields from one draw](shaping-data.md#several-fields-from-one-draw-deriveobject) |
| `aliases` | none | [a field under extra names](shaping-data.md#aliased-fields) |
| `relations` | none | [which and how many related objects](relations-and-list-sizes.md#relations) |
| `listSize` | `{ min: 1, max: 5 }` | [the length of any list](relations-and-list-sizes.md#listsize) |
| `uniqueLists` | `true`, or `false` under `qa` | [distinct scalar and enum lists](relations-and-list-sizes.md#uniquelists) |
| `countFields` | off | [counts that agree with their lists](relations-and-list-sizes.md#countfields) |
| `qa` | off | [out-of-norm data](qa-mode.md): a preset name, a config, or `false` |
| `scenario` | none | [layers to build on](scenarios.md): one or a list |
| `matchArguments` | `false` | [arguments select data](argument-matching.md): `true` or options |
| `argOverrides` | `[]` | [answer one field by its arguments](arg-overrides.md) |

Types for options declared away from the call are on [typed pools](typed-pools.md#configs-declared-away-from-the-call).
