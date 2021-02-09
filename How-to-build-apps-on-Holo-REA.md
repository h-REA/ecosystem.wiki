As an application developer, you are free to use any client language and tooling you wish to talk to Holo-REA. But some ways are easier than others.

## Recommended setup: GraphQL

**Holochain backend:**

The easiest way for JavaScript applications to connect to Holo-REA is to use the [GraphQL client library](https://github.com/holo-rea/holo-rea/tree/sprout/modules/vf-graphql-holochain). This wraps up all the complexities involved with speaking to Holochain into a simple and pluggable `GraphQLClient`.

**Mock backend:**

For frontend developers who may not wish to install and configure Holochain, we also provide a [mock API adapter](https://www.npmjs.com/package/@vf-ui/graphql-client-mock) for building against. This API is fully compatible with Holo-REA's GraphQL client and requires no backend dependencies; so developers can focus on UI work.

See the work-in-progress [marketplace app](https://github.com/holo-rea/app-offers-needs-marketplace) for a complete example of what setting up your build system to connect to multiple backends can look like.

## Custom setup: raw Websockets

For non-JavaScript apps or other applications not wanting to connect through GraphQL, Holochain provides a low-level communication layer over Websockets. See the Holochain documentation for more details on interacting with its conductor.

## Other resources

There is also a detailed video walkthrough going through the integration of Holo-REA's backend into a React app [available here](https://www.youtube.com/watch?v=FIUT_GeJ28E) (details start at about 41:00).