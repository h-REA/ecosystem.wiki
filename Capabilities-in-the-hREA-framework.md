# Capabilities in the hREA framework

What hREA can record and coordinate, and where to check rather than trust this page.

**The authority is the code, not this wiki.** hREA ships one DNA. Everything it implements is one `rea_*` module in the coordinator zome and, where it is validated, a matching module in the integrity zome. So the honest answer to "does hREA do X" is a directory listing:

- [`dnas/hrea/zomes/coordinator/hrea/src`](https://github.com/h-REA/hREA/tree/sprout/dnas/hrea/zomes/coordinator/hrea/src) is what you can call.
- [`dnas/hrea/zomes/integrity/hrea/src`](https://github.com/h-REA/hREA/tree/sprout/dnas/hrea/zomes/integrity/hrea/src) is what the network enforces.
- [The GraphQL schema](https://docs.hrea.io) is what an application actually talks to.

This page used to carry a per-module status table. It was accurate in 2022 and wrong by 2023, because a status maintained three years from its code does not stay true. It is not coming back. The 2022 text is preserved at [[Modules in the hREA framework 2022 archive]].

## The record types, as of 2026-09-16

A snapshot of the modules in the coordinator zome on the `sprout` branch. Read it as dated, and follow the links above for the live list.

**Agents and agreements.** `agent`, `agreement`, `agreement_bundle`.

**Observation.** `economic_event`, `economic_resource`, `claim`.

**Planning and coordination.** `plan`, `process`, `commitment`, `intent`, `proposal`.

**Specification.** `resource_specification`, `process_specification`, `action`, `unit`.

**Recipes.** `recipe_process`, `recipe_flow`, `recipe_exchange`.

**Place.** `spatial_thing`.

Since `happ-0.5.0-beta.1` the integrity zome enforces these rather than accepting anything: required strings, temporal ordering, quantity bounds, the action vocabulary, collection bounds and immutable-on-update fields. Earlier releases shipped stub validators, which is why a write a `0.4.0-beta` network accepted may be rejected on a `0.5.0-beta.1` one.

## What the framework does not have

Rather than a status table, two honest categories.

**Not implemented, and discussed at length in 2022:** agent relationships as a first-class governance layer, value equations for income distribution, conversations for action, compositional smart contracts, dispute resolution. The reasoning behind each, including why several were deliberately postponed, is in [[Modules in the hREA framework 2022 archive]]. Treat that text as a design record rather than a plan with dates.

**Provided by the surrounding hApp, not by hREA:** file storage, threaded discussion, notification, identity and membership beyond the ValueFlows agent record, and anything else an application needs that is not economic record-keeping. hREA composes as one DNA among yours, which is the point of shipping it as `hrea.dna`; see [[Who is building on hREA]] for how three projects arrange that.

## Interoperability

Because the interface is the ValueFlows GraphQL schema rather than an hREA-specific API, a user interface written against it can in principle be pointed at another ValueFlows backend, and applications built by different teams can exchange records without agreeing on a shared database. That is the claim the architecture is built to make good on, and the schema is where to verify it.

---

*Last reviewed: 2026-09-16.*
