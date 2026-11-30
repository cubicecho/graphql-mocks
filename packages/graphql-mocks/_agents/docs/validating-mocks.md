# Validate hand-written Apollo mocks

Find mocks that fail without an error, with `validateMocks` or `assertValidMocks`, over one mock, an array, a module or a glob.

```ts
import { assertValidMocks, validateMocks } from '@vantreeseba/graphql-mocks';
import { expect, it } from 'vitest';
import * as mocks from './mocks/index.js';

it('every mock is well formed', () => assertValidMocks(mocks));

it('reports the problems', () => {
  expect(validateMocks(mocks)).toEqual([]); // { kind, path, message, operationName }[]
});
```

It reports every problem at once:

- `request.query` isn't a parsed document, or declares no operation
- `request.variables` isn't an object or a function; `delay` or `maxUsageCount` isn't a number; `error` isn't an `Error`
- neither `result` nor `error`, or a `result` with neither `data` nor `errors`
- `result.data` is a function, isn't an object, is empty (unless `requireData: false`), or contains a function

A `result` function is checked only with `probeVariables`, which it is called with. Cycles are safe, so a module may export a built pool beside its mocks. A `mockOperationsFrom` map is checked too, which builds every entry.

Finding no mocks is one issue of `kind: 'empty'`; the rest are `'invalid'`.

## Over a glob

`containsMocks` says whether a module holds a mock without building lazy maps, so fixture-only modules can be skipped and the count asserted:

```ts
import { assertValidMocks, containsMocks } from '@vantreeseba/graphql-mocks';
import { expect, it } from 'vitest';

it('every mock module is well formed', () => {
  const modules = Object.values(import.meta.glob('./mocks/**/*.ts', { eager: true }));
  const withMocks = modules.filter(containsMocks);

  expect(withMocks.length).toBeGreaterThan(10); // a broken glob must not pass
  for (const module of withMocks) assertValidMocks(module);
});
```

`allowEmpty: true` drops the `'empty'` issue instead.
