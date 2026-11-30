# Storybook

Give every story an Apollo client with `withGraphqlMocks`, choose its state with a story parameter, and write the usual set of stories with `graphStories` and `graphListStories`.

On this page:

- [The decorator](#the-decorator)
- [The parameter](#the-parameter)
- [Sharing a client](#sharing-a-client)
- [Deriving one parameter from another](#deriving-one-parameter-from-another)
- [A set of stories from one base](#a-set-of-stories-from-one-base)
- [Without the decorator](#without-the-decorator)

## The decorator

```tsx
// .storybook/preview.tsx
import { ApolloProvider } from '@apollo/client/react';
import { type BuildMocksOptions, buildMocks } from '@vantreeseba/graphql-mocks';
import { withGraphqlMocks } from '@vantreeseba/graphql-mocks/apollo';
import type { ComponentType } from 'react';
import { schema } from './schema.js';

const buildStoryMocks = (options: BuildMocksOptions) =>
  buildMocks(schema, { seed: 1, stableIds: true, matchArguments: true, ...options });

export const decorators = [
  withGraphqlMocks(buildStoryMocks, {
    wrap: (client, story) => {
      const Story = story as ComponentType;
      return (
        <ApolloProvider client={client}>
          <Story />
        </ApolloProvider>
      );
    },
  }),
];
```

Pass the factory, not a built graph: `build` and `qa` need it, and warn without it. Annotate its parameter: the argument is a union of callables, so TypeScript doesn't infer it. `wrap` is yours, so the package depends on no renderer. `parameterName` renames the parameter. The other options are [`createMockClient`](apollo-client.md)'s, as the base every story is layered over: story options replace them key by key, and a story's `overrides` go first.

## The parameter

```ts
// SomeScreen.stories.tsx
export const Default = {}; // the default client
export const Loading = { parameters: { graphqlMocks: 'loading' } };
export const Errored = { parameters: { graphqlMocks: 'errored' } };
export const OnePanelFailing = {
  parameters: { graphqlMocks: { state: 'errored', target: 'UserById' } },
};
export const Empty = { parameters: { graphqlMocks: { build: { count: 0 } } } };
export const LongText = { parameters: { graphqlMocks: { qa: 'longText' } } };
export const Slow = { parameters: { graphqlMocks: { delay: 2000 } } };
export const Unmocked = { parameters: { graphqlMocks: false } };
```

The long form is `{ state, target, build, qa, …client and handler options }`.

## Sharing a client

A client is kept per story id and parameter, so a control re-rendering a story keeps its client, and no story answers from another's cache. `clientKey` replaces the story id, to share one on purpose:

```ts
import { type BuildMocksOptions, buildMocks } from '@vantreeseba/graphql-mocks';
import { withGraphqlMocks } from '@vantreeseba/graphql-mocks/apollo';
import { schema } from './schema.js';

withGraphqlMocks((options: BuildMocksOptions) => buildMocks(schema, options), {
  wrap: (_client, story) => story(),
  clientKey: (context) => context.title, // one client per stories file
});
```

## Deriving one parameter from another

Writing `'loading'` drops what a base set. `withState` and `withQa` keep it:

```ts
import { type MockClientOption, toMockClientParameter, withQa, withState } from '@vantreeseba/graphql-mocks/apollo';

const base = { overrides: [{ match: 'OrderById', delay: 500 }], target: 'OrderById' };

export const Loading = { parameters: { graphqlMocks: withState(base, 'loading') } };
export const LongText = { parameters: { graphqlMocks: withQa(base, 'longText') } };

export const slow = (parameter: MockClientOption) => ({
  ...toMockClientParameter(parameter), // the long form of any parameter
  delay: 2000,
});
```

`false` stays `false` in the first two.

## A set of stories from one base

`graphStories` returns `Default`, `Loading` and `Errored`. `graphListStories` adds `NoResults` (`qa: 'emptyLists'`) and `LongNames` (`qa: 'longText'`).

```ts
import { graphListStories } from '@vantreeseba/graphql-mocks/apollo';

const stories = graphListStories({ graph: { target: 'Orders', delay: 200 } });

export const Default = stories.Default;
export const Loading = stories.Loading;
export const Errored = stories.Errored;
export const NoResults = stories.NoResults;
export const LongNames = stories.LongNames;
```

- `graph` is the parameter every member is layered on. `parameterName` follows the decorator's.
- Members are `{ parameters }` objects, so `export const Default: Story = stories.Default` type-checks against your own `Story`.
- A base whose `overrides` has an entry with `data` answers ahead of the graph, so the two QA members are left out, in the type and at runtime. Where the base's type is too wide to tell, the runtime leaves them out with a warning. Data overrides on the decorator can't be seen here, and hide the QA shape too.

## Without the decorator

`resolveMockClient(source, parameter, base)` is the same resolution, for a renderer `wrap` doesn't fit. To make one story per QA preset with `MockedProvider`, map [`buildQaSets`](qa-mode.md#one-pool-per-preset) or [`buildMatrix`](scenarios.md#buildmatrix):

```ts
import { buildQaSets } from '@vantreeseba/graphql-mocks';
import { UserByIdDocument } from './queries.generated.js';
import { schema } from './schema.js';

export const variants = buildQaSets(schema, { seed: 42, profiles: ['longText'] }).map((set) => ({
  name: set.name,
  parameters: { apolloClient: { mocks: [set.mocks.mockOperation(UserByIdDocument)] } },
}));
```
