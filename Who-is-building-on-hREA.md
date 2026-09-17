# Who is building on hREA

Applications that compose hREA into their own hApp. Each entry was checked against the project's own repository rather than taken from an announcement, and each says how hREA is actually wired in, because that is the part a new project wants to copy.

**If you are building on hREA and are not listed here, please add yourself**, or [open an issue](https://github.com/h-REA/hREA/issues) and it will be added. An entry needs a public repository and a line about how the DNA is composed.

## Requests and Offers

*hAppenings Community.* [happenings-community/requests-and-offers](https://github.com/happenings-community/requests-and-offers)

A peer-to-peer bulletin board for requests and offers of skills and resources in the Holochain community, with a SvelteKit front end.

Composes a released `hrea.dna` alongside its own DNA, downloading it from the releases page at install time and pinning the version in `package.json`, currently `happ-0.4.0-beta`. Its own `happ.yaml` gives the hREA role a network seed of its own, which keeps its hREA network separate from every other installation of the same DNA. The GraphQL adapter is how the front end talks to it.

Worth reading if you want the plain case: hREA as an economic backend beside your own domain DNA, with the version pinned to a release rather than to a branch.

## Nondominium

*Sensorica.* [Sensorica/nondominium](https://github.com/Sensorica/nondominium)

Infrastructure for governing shared resources without ownership, built around an identity and governance layer of its own.

Vendors hREA rather than downloading a release, building the DNA from a checkout inside the repository and composing the result beside its own `nondominium` DNA. It bridges its own person records to hREA's ValueFlows agents, which is the interesting part of the arrangement: domain-specific governance in one DNA, canonical economic record-keeping in hREA, with an explicit bridge between them. Its integration tests run both DNAs together on two conductors.

Worth reading if your project has its own notion of identity or membership and you want to keep it separate from the ValueFlows agent record.

## Carbon Farm Network

*Carbon Farm Network.* [Carbon-Farm-Network/app-carbon-farm-network](https://github.com/Carbon-Farm-Network/app-carbon-farm-network)

Supply chain coordination for regenerative agriculture: tracking flows of material between farms, processors and buyers.

Composes `hrea.dna` together with a facets DNA of its own and a migration DNA. It is also the clearest surviving example of the older architecture: its install script still carries the seven separate module DNA downloads from `happ-0.2.0-beta`, disabled but not deleted, which is what consuming hREA looked like before the single-DNA consolidation.

Worth reading if you are migrating an application from the multi-DNA releases, or if you want to see hREA extended by a sibling DNA rather than wrapped.

---

Three entries is not the whole picture. Projects have used hREA through its GraphQL interface without vendoring anything, and earlier applications were built against the multi-DNA releases; those are recorded in [[Walkthroughs, presentations and videos]] and in the [[REA learning material trove]] rather than here. This page lists only what could be verified from a repository on 16 September 2026.

---

*Last reviewed: 2026-09-16.*
