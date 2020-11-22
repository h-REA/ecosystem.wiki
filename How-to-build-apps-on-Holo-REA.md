As an application developer, you are free to use any client language and tooling you wish to talk to Holo-REA.

The easiest way for JavaScript applications is to use the [GraphQL client library](https://github.com/holo-rea/holo-rea/tree/sprout/modules/vf-graphql-holochain). This wraps up all the complexities involved with speaking to Holochain into a simple and pluggable `GraphQLClient`.

We provide a [mock API adapter](https://www.npmjs.com/package/@vf-ui/graphql-client-mock) which is useful for building against, as it requires no backend dependencies and developers can focus on UI development without needing to deploy Holochain for testing.

See the work-in-progress [marketplace app](https://github.com/holo-rea/app-offers-needs-marketplace) for a complete example of what setting up your build system to connect to multiple backends can look like.

There is also a detailed video walkthrough going through the integration of Holo-REA's backend into a React app [available here](https://www.youtube.com/watch?v=FIUT_GeJ28E).