# Project status and roadmap

Where hREA is, as of 16 September 2026. Release notes are the authority for any detail; this page exists so that a reader does not have to reconstruct the shape of the project from a list of tags.

## Current release

**`happ-0.5.0-beta.1`**, published 10 September 2026. [Release notes](https://github.com/h-REA/hREA/releases/tag/happ-0.5.0-beta.1).

It requires **Holochain 0.7.x** and `@holochain/client` **^0.21.0**; the client and the conductor move together, and mixing 0.20 with a 0.7 conductor does not fail with a clear message. Two artifacts ship: `hrea.dna` to compose into your own hApp, and `hrea.happ` to run hREA on its own.

Two things make this release different from the ones before it. It moves onto Holochain 0.7, and it is the first release where the integrity zome **enforces** the ValueFlows rules rather than declaring them: earlier releases shipped stub validators that accepted almost anything. A write that a `happ-0.4.0-beta` network accepted may now be rejected, with a message naming the rule.

The matching GraphQL adapter is `@valueflows/vf-graphql-holochain@0.700.0-rc.0`. From here the adapter's version line tracks the DNA line: `0.700.x` with the Holochain 0.7 releases, `0.600.x` with the 0.6 ones.

If you are integrating, start at [`docs/consuming-a-release.md`](https://github.com/h-REA/hREA/blob/sprout/docs/consuming-a-release.md), which covers which artifact you want, how to compose the DNA into your own `happ.yaml`, and the version pinning contract.

## The release line

| Release | Date | What it marks |
|---|---|---|
| [`happ-0.5.0-beta.1`](https://github.com/h-REA/hREA/releases/tag/happ-0.5.0-beta.1) | 2026-09-10 | Holochain 0.7, ValueFlows 1.0 surface, real integrity validation |
| [`happ-0.4.0-beta`](https://github.com/h-REA/hREA/releases/tag/happ-0.4.0-beta) | 2026-07-27 | The Holochain 0.6 line |
| [`happ-0.3.x-beta`](https://github.com/h-REA/hREA/releases) | 2025 | Iteration on the single-DNA architecture |
| [`happ-0.2.0-beta`](https://github.com/h-REA/hREA/releases/tag/happ-0.2.0-beta) | 2023-11 | The last release of the multi-DNA architecture |

Upgrades between DNA lines are not migrations. The DNA hash changes, so a network on a new release is a different network and earlier data does not carry over. Older releases are never deleted or re-tagged, so staying on an older line remains possible.

## ValueFlows 1.0

`happ-0.5.0-beta.1` implements the ValueFlows 1.0 surface: `Proposal.purpose` with the `offers` and `requests` queries that partition on it, `Claim` with `settles`, `SpatialThing`, `AgreementBundle`, `ResourceSpecification.mediumOfExchange`, and the reciprocal links on events and commitments.

ValueFlows 1.0 also removed `ProposedIntent`, `Satisfaction` and `Fulfillment` as separate classes; they are direct fields now. Code written against an earlier version will need adjusting, and the release notes spell out how.

**This project does not claim conformance.** Implementing the classes and passing your own tests is not the same as a published conformance profile stating which classes and properties are implemented, stubbed or experimental. No such profile exists yet, and the ValueFlows specification, not hREA, is where one would belong.

## What is being worked on

hREA is maintained by a small number of people working part time, so treat any roadmap as a direction rather than a schedule. The current direction, after the 0.7 and ValueFlows 1.0 work landed:

- stabilising the 0.5 line, since real validation is new and will surface writes that older networks accepted
- the explorer in [`ui/`](https://github.com/h-REA/hREA/tree/sprout/ui), which is the fastest way to see hREA's data model working
- keeping the GraphQL adapter in lockstep with the zome, because that interface is what consuming applications actually depend on

Open work, and the place to propose some, is [the issue tracker](https://github.com/h-REA/hREA/issues).

---

*Last reviewed: 2026-09-16.*
