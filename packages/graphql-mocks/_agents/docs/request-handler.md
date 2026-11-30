# A handler for any operation

`mocks.toRequestHandler()` answers every query and mutation from the graph with no registration, forces chosen operations into loading, error or fixed data, and records what was asked.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';
import { schema } from './schema.js';

const mocks = buildMocks(schema, { seed: 1, stableIds: true });
const handler = mocks.toRequestHandler({ matchArguments: true });

const { data, errors } = await handler<{ user: { name: string } }>({
  query: parse('query UserById($id: ID!) { user(id: $id) { name } }'),
  variables: { id: 'User-2' },
});

handler.calls[0]?.operationName; // 'UserById'; also operationType, variables, document
handler.reset(); // clears the memo, the calls and the used `once` overrides
```

Results are remembered by document text and variables, so a refetch gets the same rows. `memoize: false` draws again each time. Only values from execution are returned, so results hold no cycles and never a pooled object. An [Apollo client](apollo-client.md) wraps this handler.

## Overrides

The first whose `match` accepts the operation wins, so put `once` entries and narrow matches first.

```ts
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { parse } from 'graphql';
import { schema } from './schema.js';

const TodosQuery = parse('query Todos { todos { id title } }');

const handler = buildMocks(schema).toRequestHandler({
  delay: { min: 20, max: 80 },
  overrides: [
    { match: 'Users', errors: 'first time only', once: true },
    {
      match: 'Users',
      data: (_operation, fromGraph) => ({
        users: (fromGraph as { users: unknown[] }).users.slice(0, 1),
      }),
    },
    { match: 'UserById', loading: true },
    { match: TodosQuery, errors: 'Something went wrong' },
    { match: (operation) => operation.operationType === 'mutation', networkError: 'offline' },
  ],
});
```

| Field | Does |
|---|---|
| `match` | an operation name, a document (the same object) or a predicate. Left out, every operation |
| `data` | the value, or a function of the operation and the graph's data |
| `errors` | resolves `{ data: null, errors }`, from a message, a formatted error or a list |
| `networkError` | rejects, with an `Error` or a message |
| `loading` | never settles, and starts no timer |
| `delay` | replaces the handler's delay for this operation |
| `once` | applies once. Use it with `errors`, `networkError` or `loading`; with `data`, see [common mistakes](common-mistakes.md#expecting-a-data-override-to-run-on-every-request) |

An override's `data` is remembered like any other result.

## Other options

- `onOperation(info)` runs before each operation resolves.
- `onExecutionError`: the errors from running against the graph are always on the result. `'warn'` (the default) also logs them, `'silent'` doesn't, `'throw'` throws synchronously from the call.
- `matchArguments` replaces the graph's setting for this handler.
- A subscription resolves one payload and completes, with a warning.

## Default, loading and errored

`mockScenarios(base, target)` returns the three handler options a component is usually exercised with. Without a target every operation is put in the state.

```ts
import { buildMocks, mockScenarios } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const mocks = buildMocks(schema);
const states = mockScenarios({ matchArguments: true }, 'UserById'); // or a document, a predicate, a list

mocks.toRequestHandler(states.default);
mocks.toRequestHandler(states.loading); // UserById never settles, the rest resolve
mocks.toRequestHandler(states.errored); // UserById gives { data: null, errors }
```
