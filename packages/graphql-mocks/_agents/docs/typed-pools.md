# Typed pools

Pass a type map to `buildMocks` so pools, lookups and options are typed, by hand or from the codegen plugin.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import type { Todo, User } from './__generated__/graphql.js';
import { schema } from './schema.js';

const mocks = buildMocks<{ User: User; Todo: Todo }>(schema);
mocks.User; // User[]
mocks.Post; // unknown[], not in the map
```

The map can't be inferred from the schema. Generate it with [`@vantreeseba/graphql-mocks-codegen`](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks-codegen/_agents/docs/01-install.md), which emits `SchemaTypeMap`. Make it the default on your own wrapper:

```ts
import { type BuildMocksOptions, type MockResult, buildMocks } from '@vantreeseba/graphql-mocks';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';
import { schema } from './schema.js';

export function getMocks<TTypes extends Record<string, unknown> = SchemaTypeMap>(
  options?: BuildMocksOptions<TTypes>,
): MockResult<TTypes> {
  return buildMocks<TTypes>(schema, options);
}

getMocks().User; // User[]
```

`Maybe<T>` fields stay nullable in the type, while the data has no nulls unless `nullChance` or a QA profile adds them.

## Configs declared away from the call

Each structured option has an exported type that takes the same map: `CountConfig`, `OverridesConfig`, `FixturesConfig`, `DeriveConfig`, `ObjectDeriveConfig`, `AliasesConfig`, `RelationsConfig`, `ListSizeConfig`, `UniqueListsConfig`, `CountFieldsConfig`, `StableIdsConfig`, `Scenario`, `ScenarioMap`.

```ts
import { type BuildMocksOptions, type DeriveConfig, buildMocks } from '@vantreeseba/graphql-mocks';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';
import { schema } from './schema.js';

const derive: DeriveConfig<SchemaTypeMap> = {
  User: {
    fullName: (self) => `${self.firstName} ${self.lastName}`, // checked against the map
    todoCount: (self) => self.todos.length, // not in the map: any return, `self` still typed
  },
};

buildMocks<SchemaTypeMap>(schema, { derive });

const userDerives: NonNullable<DeriveConfig<SchemaTypeMap>['User']> = { fullName: () => 'Ada' };
const untyped: BuildMocksOptions = { derive: { User: userDerives } }; // assignable with no map
```

In `overrides`, `derive`, `deriveObject` and `fixtures`, type names are checked, and a field the map has is checked against its type. A field it doesn't have is accepted, so a misspelled field name compiles. `fixtures` then throws for it, and a derive warns.

A pooled object is typed by the map alone, so reading a field only the mock has takes a cast.

## Root fields in a typed config

The codegen map leaves out `Query`, `Mutation` and `Subscription`, so `relations` and `listSize` reject them. Add the type:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import type { User } from './__generated__/graphql.js';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';
import { schema } from './schema.js';

type Types = SchemaTypeMap & { Query: { users: User[] } }; // or the generated Query type

buildMocks<Types>(schema, { relations: { Query: { users: 3 } } });
```

There is still no `mocks.Query` pool at runtime.
