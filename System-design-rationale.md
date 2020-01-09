# System design rationale

This page explores the thinking and reasoning behind the proposed [[Modules in the HoloREA framework]].

<!-- MarkdownTOC levels="2,3" -->

- [Terminology](#terminology)
- [Constraints & features of the platform](#constraints--features-of-the-platform)
- [Guiding truths](#guiding-truths)
    - [Holochain guiding truths](#holochain-guiding-truths)
    - [REA guiding truths](#rea-guiding-truths)
- [Guiding questions](#guiding-questions)
- [Overarching assumptions](#overarching-assumptions)
    - [General software architecture](#general-software-architecture)
    - [Holochain app architecture](#holochain-app-architecture)
- [Overarching patterns](#overarching-patterns)
    - [Advantages of modularisation](#advantages-of-modularisation)
    - [Disadvantages of modularisation](#disadvantages-of-modularisation)
- [Assumptions to check](#assumptions-to-check)
    - [Holochain](#holochain)
    - [REA](#rea)
- [Open questions for Holochain team](#open-questions-for-holochain-team)
    - [Group agent functionality](#group-agent-functionality)
    - [Data integrity](#data-integrity)
    - [Addressing](#addressing)
    - [Packaging and deployment](#packaging-and-deployment)

<!-- /MarkdownTOC -->




## Terminology

- People using our apps are equal **participants within** a system, not **users of** a system.
- **Module**: in the context of this discussion, a 'module' refers to a logically discrete component of ValueFlows functionality and is delivered as a **framework DNA**.
- **Framework DNA**: a Holochain app DNA built as part of the Holo-REA framework. Includes both backend DNA code and one or more 'default' UI apps. *Every framework DNA is a separate, isolated, one-click installable Holochain network.*
    - Framework DNAs have Apache-style licenses.
    - Framework DNAs can be built and contributed to by any external contributors.
    - Ongoing effort is made to reward contributors (technical and non-technical) for their contributions to this digital commons.
- **Third-party DNA**: a Holochain app developed by an external developer for another organisation or company's purposes which aims to consume the functionality of Holo-REA DNA modules.
- **Dependent DNA**: a Holochain app DNA provided by an unrelated project team which can be deployed into a network and integrated with **framework DNA** components.
    - Our goal in the recommendations presented on this list is to aim for Apache-compatible licensing, but your individual use-case may allow for mixing other license styles. Decomposable, pluggable, highly configurable options will take priority over less flexible or less easily integrated modules.
- **Framework zome**: a Holochain app zome module bundled as a Rust crate. Like a DNA, it includes both 'backend' DNA code and one or more apps. The difference is that it provides functionality *relative to* a **framework DNA**, not *independently of* a **framework DNA**. In other words, its data is stored once for every module it is paired with, rather than in one single network-global store.

## Constraints & features of the platform

- Participants *must* manage their own updates to application code
- Every action *must* have an agent ID, nothing is anonymous unless the calling agent is anonymous; and that anonymity is only pseudo-anonymity
- Participants *may* act on behalf of other agents via capability tokens, but the acting agent ID is still written when taking such actions


## Guiding truths

- Groups of people collaborate together in *networks*.
- A network and its rules of operation are encapsulated in a **DNA**.
    - Thus, there is an exact correlation between a DNA and the group of people collaborating within it.
- The same group of people may utilise multiple DNAs, all cooperating together, to coordinate their actions as a whole.
    - Different members of a shared group may have access to different sets of DNAs. Thus, the boundaries between groups can be softened in a deliberate way by configuring different bridges between networks.

### Holochain guiding truths

- Holochain's architecture does not allow agent keys that are under the control of multiple entities. An agent key corresponds to a single device; that device is *always* a single point of failure.
    - As such, any "group agent" abstractions created for Holochain apps need to be implement as just that - abstractions.
- It is not possible to create a capability token and lock it up within a DNA somehow, so that it can *only* be used in operations that are triggered by the DNA (rather than triggered directly by an agent). Any capability token created can always be used in its raw form by a savvy human agent.
- It is possible to create entries of types defined in other zomes, provided the target zome is in the same DNA. This allows for behaviours where the logic of a module needs to be constrained. You can see this in operation in the bindings between the `EconomicEvent` and `EconomicResource` zomes- if event were to `call` the resource creation process through the zome API gateway, then third-parties would be able to call that method directly as well and thus bypass the resource field instantiation logic that depends on the event data.
- Entry types can only be defined once per DNA. It crashes Holochain to have the same entry type defined in multiple zomes within the same DNA.
- We shouldn't see cross-zome or cross-DNA communication as a significant performance issue, nor let it influence our design choices. [Via](https://chat.holochain.org/appsup/pl/7x35bffjfbysfk3bkjo1h8othw) [@lucksus](https://github.com/lucksus): *"The extra run-time effort of spawning a clean WASM sandbox for this other call is something that was optimized a bit and will get optimized even more in the future. That should not be a reason to not do that."*
- There is always a copy of any publicly published DHT entry stored in the local source chain of the agent who authored it. Thus no extra effort is needed to manage data sovereignty.
    - Counter-signing a record means manually sharing the provenance metadata between two different agent's source chains.

### REA guiding truths

[@bhaugen](https://github.com/bhaugen) has started a great list of these stemming from past experience at [holo-rea#30](https://github.com/holo-rea/holo-rea/issues/30).


## Guiding questions

- What is the *semantic meaning* of the relationships *between networks*?
    - This differs from relationships *between participants*, which cross-cut network relationships in a different configuration. You may have many networks of people sharing use of many networks of a system.
    - This also differs from the *actual* relationships between participants in the real world, which are captured in `Agreements`, `Commitments` and `EconomicEvents`.
- What are the useful user interfaces that could be included with each 'backend' DNA?


## Overarching assumptions

### General software architecture

- It is better to have a system composed of small, modular, highly independent building blocks than a system composed of larger more complex building blocks.
    - We don't have all the answers, and this is a journey&mdash; not a destination. We need to create room for experimentation.
    - Small things are easier to build and maintain- see the unix design philosophy of "do one thing, do it well".

### Holochain app architecture

- Zomes add namespacing to groups of functionality within a DNA, and are appropriate when logic needs to be reused in different DNAs but data needs to be stored locally (separately) within every DNA.
- DNAs are entirely separate networks, and are appropriate when a feature requires both its own independent storage and functionality. 
- It adds little friction to split functionality between DNAs or zomes rather than having things bundled together into the same module; it simply requires different helper methods be used to manage the logic.
- By decoupling functionality you enable more permeable membranes between groups by creating small pockets of functionality that participants in slightly wider circles of trust can engage in.


## Overarching patterns

- DNAs should be developed as specific, atomic pieces of functionality.
- Boundaries between ontologies, or between concepts within ontologies, are the optimal places to have module separation in the overall architecture.
    - There should be some ontological significance to the separation of logic between different framework DNAs; or a strongly beneficial outcome derived from their separation.
- Modules are released as paired libraries: one component is the Holochain app DNA; the other is the Rust crate for integrating the framework DNA with third-party DNAs.
    - For many utility DNAs, a common pattern will be to have a single "global" network deployed as the default network to be targeted by the Rust crate library functions.
- Common ValueFlows framework code is best managed as library crates. This allows different VF datatypes to be shared between app DNA boundaries more easily and for foreign DNAs to parse and validate the data of their peers.

More outlined in https://github.com/holo-rea/holo-rea/issues/26.


### Advantages of modularisation

**(or&mdash; disadvantages of bundling)**

- Simplified upgrade paths
    - No development effort needed to upgrade third-party modules
    - No need for developers to migrate third-party data when upgrading framework modules
- Less frequent upgrades needed for each component
- Easy to experiment with alternate functionality and swap out components; even possible for non-technical participants
- Allows for emergent patterns of network configurations & more permeable / inclusive collaboration spaces
- Smaller DHTs and reduced storage overhead for DHT peers
- (minor optimisation) fewer typecast attempts needed for retrieving data in '[reference resolvers](https://www.apollographql.com/docs/apollo-server/federation/implementing/)'


### Disadvantages of modularisation

**(or&mdash; advantages of bundling)**

- Higher volume of upgrades for each participant to manage overall (upgrades can't be "bundled" together)
- Reduced ability for developers to reason about dependencies
    - Points to a need for loose coupling between modules (weak address-based linking)
    - 'Zome traits' are coming to alleviate this
- Inability to easily validate against data from other modules
    - Paired framework crates & helper functions should alleviate this
- Network overhead in forwarding requests between modules
    - May be so minor as to be considered insignificant?
- Complexity in configuring initial application installation (lots of bridging)
- More centralised data architecture as fewer peers per DHT to distribute storage




## Assumptions to check

### Holochain

- It is still possible to validate an entry from another zome or DNA within a validation handler
    - The entry can be read as a raw `JsonString` via `call()`
    - The entry can be manually decoded into its destination struct via use of shared framework code, after which fields can be accessed
    - The only thing which is indeterminate is whether the entry in question has been written yet
- Most intra-entry validation will only involve checking the presence of the external entity
    - May be advisable to have a 'record exists' API on every DNA; however...
    - We may not want to implement this, since 'untrusted' external entities linking in to a network would be non-validateable
        - Determination of whether to fire cross-check logic should come from zome trait
- We can have arbitrary numbers of DNAs connected, detected and managed as remote connections

### REA

- Isolating sections of the ValueFlows specification which are experimental or have been contentious in their implementation into their own DNAs is a good idea.






## Open questions for Holochain team

### Group agent functionality

- What do we think of a pattern for capability management DNA which applies capabilities to *other* DNAs?
    - Why it would need to be an app, could it not just be a configuration generator for 'app bundles'?
    - Does it really need to be distributed?

- Can you generate arbitrary capability tokens on the fly & validate them by hand within a zome callback?
- Can you generate a capability token for a non-agent identity?
    - Can I verify a capability token against a non-agent identity?
    - Validation callbacks might be much more appropriate way of doing this: they could check the [agent-relationships](https://github.com/holo-rea/ecosystem/wiki/Modules-in-the-HoloREA-framework#agent-relationships) DNA

### Data integrity

- How can transaction atomicity be handled in Holochain apps?
    - Currently, validation for links is deferred until the source entry is present, as a special case.
    - Eventually there will be a general-purpose framework for describing dependencies between entries and links.
    - See [issue with `EconomicEvent` validation](https://github.com/holo-rea/holo-rea/issues/99) as an example of the repercussions of this limitation.

- Are validation callbacks allowed to `call`?
    - For now they can, but it's probably a code smell (leads to nondeterministic validation). Instead, it's expected that the "data dependency framework" and transactional capabilities to be added in future will provide all the necessary functionality for validating entries and links in foreign zomes and DNAs; whilst also ensuring the absence of nondeterminism in validation logic.

### Addressing

- How can one bridge to an arbitrary number of DNAs which all provide the same zome traits?
    - We're expecting there to be a way that one can connect multiple DNAs which satisfy the same trait, which the target DNA can then iterate through to apply particular operations against all of the conforming DNAs.

- What's the best way of implementing general-purpose data lookups by network hash / entry hash?
    - How do I call a remote DNA by network hash rather than bridge ID? **(should be coming soon)**

### Packaging and deployment

- How will 'UI DNA packages' work? What will be involved in releasing Holochain apps with no DNA backend which connect to *other* installed DNAs?
    - Don't yet know the exact form this will take, but will be possible (via [@wollum](https://github.com/wollum))

- What will configuring an app like a Holo-REA installation look like to the end-participant; regarding the need for so many bridge configurations?
    - Will be done via capabilities, not much else known yet
    - See https://github.com/Holo-Host/hp-admin

- How will data migration look when upgrading an hApp? What is the usability cost to the end-participant?
    - Unresolved problem for hApps... requires a workable implementation to be considered "production capable".
    - You cannot change agent keys in the update process (for continuity)
