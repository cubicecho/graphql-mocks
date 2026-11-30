# Install and configure

Generate a `SchemaTypeMap` with GraphQL Code Generator, so `buildMocks<SchemaTypeMap>` from `@vantreeseba/graphql-mocks` returns typed pools without a cast.

```sh
npm install --save-dev @vantreeseba/graphql-mocks-codegen @graphql-codegen/cli @graphql-codegen/typescript graphql
npm install --save-dev @vantreeseba/graphql-mocks @faker-js/faker
```

Emit the map beside the file your `typescript` plugin (or the `client` preset) writes:

```ts
// codegen.ts
import type { CodegenConfig } from '@graphql-codegen/cli';

const config: CodegenConfig = {
  schema: './schema.graphql',
  generates: {
    './src/__generated__/graphql.ts': { plugins: ['typescript'] },
    './src/__generated__/schema-type-map.ts': {
      plugins: ['@vantreeseba/graphql-mocks-codegen'],
      config: { typesImportPath: './graphql.js' }, // './graphql' is the default
    },
  },
};

export default config;
```

Run `npx graphql-codegen`, then pass the map:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';
import { schema } from './schema.js';

const mocks = buildMocks<SchemaTypeMap>(schema);

mocks.User; // User[]
mocks.find('Todo', (todo) => todo.done); // Todo | undefined
```

## Generated output

For object types `User` and `Todo`:

```ts
import type * as Types from './graphql.js';
export type SchemaTypeMap = {
  Todo: Types.Todo;
  User: Types.User;
};
```

Keys are the schema's type names, which name the pools, and values the generated types, named by codegen's naming convention. Every object type is there, sorted, except the root operation types. Interfaces, unions, scalars and enums have no pool, so they are left out.

The package loads with `import` and with `require`, since the `graphql-codegen` command requires its plugins.

## Options

| Option | Default | Does |
|---|---|---|
| `typeMapName` | `SchemaTypeMap` | the name of the type |
| `typesImportPath` | `./graphql` | the module the generated types come from, relative to the map |
| `typesNamespace` | `Types` | the name they are imported under |
| `namingConvention` | codegen's own | the convention the types were generated with |

A name or path that isn't a string fails the run.
