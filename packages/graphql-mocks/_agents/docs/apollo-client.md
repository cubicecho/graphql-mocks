# An Apollo client backed by the graph

Build an `ApolloClient`, or just its link, that answers every operation from the mocks, with the `@vantreeseba/graphql-mocks/apollo` entry. It needs `@apollo/client` 3.8 or later, below 5.

```tsx
import { ApolloProvider } from '@apollo/client/react';
import { render } from '@testing-library/react';
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { type MockHandlerOptions, createMockClient } from '@vantreeseba/graphql-mocks/apollo';
import type { ReactElement } from 'react';
import { schema } from './schema.js';

export function renderWithMocks(ui: ReactElement, options: MockHandlerOptions = {}) {
  const mocks = buildMocks(schema, { seed: 1, stableIds: true, matchArguments: true });
  const handler = mocks.toRequestHandler(options);
  const client = createMockClient(handler);
  return { mocks, handler, ...render(<ApolloProvider client={client}>{ui}</ApolloProvider>) };
}
```

`createMockClient(source, options)` takes a graph, a [handler](request-handler.md) or a factory `(options) => buildMocks(…)`. Options are the handler's plus the client's:

```ts
import { createMockClient } from '@vantreeseba/graphql-mocks/apollo';
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { schema } from './schema.js';

const client = createMockClient(buildMocks(schema), {
  delay: 300,
  overrides: [{ match: 'Users', errors: 'boom' }],
  defaultOptions: { query: { fetchPolicy: 'cache-first' }, mutate: { errorPolicy: 'all' } },
});
```

- Each call has its own `InMemoryCache`. `cache` replaces it.
- `query` and `watchQuery` default to `fetchPolicy: 'no-cache'` and `errorPolicy: 'all'`, so an error is a state to render rather than a rejection. `defaultOptions` merges over them per operation kind, then per key. To test cache behavior, set a caching `fetchPolicy`.
- `link` replaces the mock link, and the handler options with it. `clientOptions` is anything else the constructor takes.
- Handler options beside a handler you pass in are ignored: give them to `toRequestHandler`.

`mockLink` is the link alone:

```ts
import { ApolloClient, InMemoryCache } from '@apollo/client';
import { buildMocks } from '@vantreeseba/graphql-mocks';
import { mockLink } from '@vantreeseba/graphql-mocks/apollo';
import { schema } from './schema.js';

const handler = buildMocks(schema).toRequestHandler({
  overrides: [{ match: 'Users', loading: true }],
});
const client = new ApolloClient({ cache: new InMemoryCache(), link: mockLink(handler) });
// later: handler.calls
```

For Storybook, use [the decorator](storybook.md).
