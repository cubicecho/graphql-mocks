# Common mistakes

Mistakes that leave the generated map failing to compile or missing a type, each with its fix.

## A naming convention that differs from the types' own

When only the `typescript` output sets `namingConvention`, the map refers to names that don't exist (`has no exported member named 'Aws_User'`). Set it once, for both:

```ts
import type { CodegenConfig } from '@graphql-codegen/cli';

const config: CodegenConfig = {
  schema: './schema.graphql',
  config: { namingConvention: 'keep' },
  generates: {
    './src/__generated__/graphql.ts': { plugins: ['typescript'] },
    './src/__generated__/schema-type-map.ts': { plugins: ['@vantreeseba/graphql-mocks-codegen'] },
  },
};

export default config;
```

## Types in a file that isn't `./graphql`

The map imports `./graphql`, from its own folder. Any other file needs `typesImportPath`, written as an import from the map's file: `'../gen/types'`, not a path from the project root.

## No extension under NodeNext

With `moduleResolution` set to `node16` or `nodenext`, `./graphql` fails with `Relative import paths need explicit file extensions`. Set `typesImportPath: './graphql.js'`.

## Emitting into the `typescript` output

With both plugins in one file, the map still imports `./graphql`. That works only when the file is `graphql.ts`, which then imports itself. Give the map its own file.

## Expecting `Query` in the map

The root types have no pool, so `buildMocks<SchemaTypeMap>(schema, { relations: { Query: … } })` doesn't compile. Add the one you configure:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import type { User } from './__generated__/graphql.js';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';
import { schema } from './schema.js';

buildMocks<SchemaTypeMap & { Query: { users: User[] } }>(schema, {
  relations: { Query: { users: 3 } },
});
```
