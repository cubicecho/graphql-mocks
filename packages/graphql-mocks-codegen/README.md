<!-- AI agents: read llms.txt and _agents/docs/ for the full, version-matched API. -->

# @vantreeseba/graphql-mocks-codegen

A [GraphQL Code Generator](https://the-guild.dev/graphql/codegen) plugin that emits a `SchemaTypeMap`,
a `{ TypeName: GeneratedType }` map of every object type in your schema. Hand it to
[`@vantreeseba/graphql-mocks`](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks/README.md)'s
`buildMocks<TTypes>` and the mock pools come back typed without a cast, with no map to keep in step by hand.

## Install

```bash
npm install --save-dev @vantreeseba/graphql-mocks-codegen @graphql-codegen/cli @graphql-codegen/typescript graphql
npm install --save-dev @vantreeseba/graphql-mocks @faker-js/faker
```

## Quick start

Emit the map beside the file your `typescript` plugin writes:

```ts
// codegen.ts
import type { CodegenConfig } from '@graphql-codegen/cli';

const config: CodegenConfig = {
  schema: './schema.graphql',
  generates: {
    './src/__generated__/graphql.ts': { plugins: ['typescript'] },
    './src/__generated__/schema-type-map.ts': {
      plugins: ['@vantreeseba/graphql-mocks-codegen'],
      config: { typesImportPath: './graphql.js' },
    },
  },
};

export default config;
```

Run `npx graphql-codegen`, then:

```ts
// src/mocks.ts
import { readFileSync } from 'node:fs';
import { buildMocks } from '@vantreeseba/graphql-mocks';
import type { SchemaTypeMap } from './__generated__/schema-type-map.js';

export const mocks = buildMocks<SchemaTypeMap>(readFileSync('./schema.graphql', 'utf8'));

mocks.User; // User[], typed
```

## Documentation

- [Install and configure](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks-codegen/_agents/docs/01-install.md), with every option and the generated output
- [Common mistakes](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks-codegen/_agents/docs/common-mistakes.md)
- [How to use graphql-mocks](https://github.com/cubicecho/graphql-mocks/blob/main/docs/getting-started.md), which shows where the map fits in
- [Index for agents](https://cdn.jsdelivr.net/npm/@vantreeseba/graphql-mocks-codegen/llms.txt), as `llms.txt`
- [Changelog](https://github.com/cubicecho/graphql-mocks/blob/main/CHANGELOG.md)

## License

[MIT](https://github.com/cubicecho/graphql-mocks/blob/main/packages/graphql-mocks-codegen/LICENSE)
