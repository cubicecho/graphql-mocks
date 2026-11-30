# Mocks for Apollo's MockedProvider

Build `MockedProvider` entries with no hand-written data: `mocks.mockOperation` resolves the result from the graph, and the standalone form takes data you supply.

On this page:

- [From the graph](#from-the-graph)
- [From your own data](#from-your-own-data)
- [Success, loading and error](#success-loading-and-error)
- [One mock for many variables](#one-mock-for-many-variables)
- [Reading a mock back](#reading-a-mock-back)
- [A whole document module](#a-whole-document-module)

## From the graph

```tsx
import { MockedProvider } from '@apollo/client/testing/react';
import { render } from '@testing-library/react';
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { UserByIdDocument } from './queries.generated.js';
import { UserCard } from './UserCard.js';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { seed: 1, stableIds: true });

render(
  <MockedProvider mocks={[mocks.mockOperation(UserByIdDocument)]}>
    <UserCard />
  </MockedProvider>,
);
```

Apollo Client 3 exports `MockedProvider` from `@apollo/client/testing`.

A mock matches any variables, any number of times, unless you say otherwise:

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { UserByIdDocument } from './queries.generated.js';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { stableIds: true });

mocks.mockOperation(UserByIdDocument, {
  variables: { id: 'User-0' }, // an exact match, or a predicate (variables) => boolean
  matchArguments: true, // let those variables select the data
  delay: 50,
  maxUsageCount: 1,
});
```

`transform: (data, variables) => data` edits the resolved data, and `error` makes the mock fail.

## From your own data

```ts
import { mockOperation } from '@vantreeseba/graphql-mocks';
import { UserByIdDocument } from './queries.generated.js';

mockOperation(UserByIdDocument, { user: { id: 'u1', name: 'Ada' } }, { delay: 50 });
```

`data` is checked against the document's result type. The same `variables`, `delay`, `error` and `maxUsageCount` options apply.

## Success, loading and error

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { UserByIdDocument } from './queries.generated.js';
import { schema } from './schema.js';

const variants = buildMocks(schema).mockOperationVariants(UserByIdDocument);
variants.withResults;
variants.withLongLoadTime; // a delay of 1,000,000 ms, with the same data
variants.withError; // an error naming the operation, or options.error
```

`mockOperationVariants(document, data, options)` is the standalone form.

## One mock for many variables

Pass a function of the variables, or `dynamic: true` on the graph's form to resolve on each request:

```ts
import { buildMocks, mockOperation } from '@vantreeseba/graphql-mocks';
import { UserByIdDocument } from './queries.generated.js';
import { schema } from './schema.js';

mockOperation(UserByIdDocument, (variables) => ({ user: { id: variables.id, name: 'Ada' } }));

const mocks = buildMocks(schema, { stableIds: true });
mocks.mockOperation(UserByIdDocument, { dynamic: true, matchArguments: true });
```

`result` is then a function, so `mock.result?.data` no longer reads: use `dataOf`.

## Reading a mock back

`dataOf` unwraps a mock's data without optional chaining, so a renamed field is a type error rather than an empty list:

```ts
import { buildMocks, dataOf } from '@vantreeseba/graphql-mocks';
import { UserByIdDocument } from './queries.generated.js';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { stableIds: true });
const name = dataOf(mocks.mockOperation(UserByIdDocument)).user?.name;

const dynamic = mocks.mockOperation(UserByIdDocument, { dynamic: true, matchArguments: true });
dataOf(dynamic, { id: 'User-1' }); // a function result needs the variables; they default to {}
```

It throws for an error mock, or one with no data.

## A whole document module

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import * as operations from './queries.generated.js';
import { schema } from './schema.js';

const operationMocks = buildMocks(schema).mockOperationsFrom(operations);
operationMocks.UserByIdDocument.withResults;
```

Keys are export names, and exports that aren't operations are skipped. Entries are built on first read, so spreading the map builds them all.

To check hand-written mocks, see [validating mocks](validating-mocks.md).
