# How to build apps on hREA

The developer documentation lives with the code, not on this wiki, because documentation that ships beside the thing it describes stays true for longer.

- **[docs.hrea.io](https://docs.hrea.io)** is the GraphQL API reference: the ValueFlows schema as hREA serves it, which is the interface your application actually calls.
- **[`docs/` in the repository](https://github.com/h-REA/hREA/tree/sprout/docs)** covers the rest: [getting started](https://github.com/h-REA/hREA/blob/sprout/docs/getting-started.md), [architecture](https://github.com/h-REA/hREA/blob/sprout/docs/architecture.md), [repository structure](https://github.com/h-REA/hREA/blob/sprout/docs/repository-structure.md) and [contributing](https://github.com/h-REA/hREA/blob/sprout/docs/contributing.md).
- **[`docs/consuming-a-release.md`](https://github.com/h-REA/hREA/blob/sprout/docs/consuming-a-release.md)** is the one to read first if you are adding hREA to an existing hApp. It covers which release artifact you want, how to compose `hrea.dna` into your own `happ.yaml`, and how to pin versions so an upgrade is a decision rather than a surprise.

Two things worth knowing before you start, both of which have cost people time:

**The DNA hash is the network.** Composing a different release of `hrea.dna`, or changing the network seed or DNA properties, produces a different network. There is no in-place migration between release lines, so pin the version deliberately.

**The client and the conductor move together.** Each release names the Holochain version and the `@holochain/client` version it expects. Mixing versions does not fail with a clear message, so match them from the release notes rather than from habit.

For how three existing applications arrange all this, see [[Who is building on hREA]].

---

*Last reviewed: 2026-09-16.*
