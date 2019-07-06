# Modules in the HoloREA framework

**Work in progress!** Content not yet final, pending discussion with other HoloREA core contributors.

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
- [Core module breakdown](#core-module-breakdown)
    - [Agent relationships](#agent-relationships)
    - [Specification](#specification)
    - [Observation](#observation)
    - [Planning](#planning)
    - [Recipe](#recipe)
    - [Appreciation](#appreciation)
    - [Claim](#claim)
    - [Agreement](#agreement)
    - [Proposal](#proposal)
    - [Ontology](#ontology)
    - [Registry](#registry)
- [Specialised module breakdown](#specialised-module-breakdown)
    - [Conversations for Action](#conversations-for-action)
    - [Compositional smart contracts](#compositional-smart-contracts)
    - [Legal dispute resolution](#legal-dispute-resolution)
- [Dependent module breakdown](#dependent-module-breakdown)
    - [Personas](#personas)
    - [Links](#links)
    - [Location mapping](#location-mapping)
    - [File uploads](#file-uploads)
    - [Indexing](#indexing)
    - [Threaded conversations](#threaded-conversations)
- [UI framework](#ui-framework)
    - [UI collaboration](#ui-collaboration)

<!-- /MarkdownTOC -->




## Terminology

- People using our apps are equal **participants within** a system, not **users of** a system.
- **Module**: in the context of this discussion, a 'module' refers to a logically discrete component of ValueFlows functionality and is delivered as a **framework DNA**.
- **Framework DNA**: a Holochain app DNA built as part of the HoloREA framework. Includes both backend DNA code and one or more 'default' UI apps. *Every framework DNA is a separate, isolated, one-click installable Holochain network.*
    - Framework DNAs have Apache-style licenses.
    - Framework DNAs can be built and contributed to by any external contributors.
    - Ongoing effort is made to reward contributors (technical and non-technical) for their contributions to this digital commons.
- **Third-party DNA**: a Holochain app developed by an external developer for another organisation or company's purposes which aims to consume the functionality of HoloREA DNA modules.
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

- We shouldn't see cross-zome or cross-DNA communication as a significant performance issue, nor let it influence our design choices. [Via](https://chat.holochain.org/appsup/pl/7x35bffjfbysfk3bkjo1h8othw) [@lucksus](https://github.com/lucksus): *"The extra run-time effort of spawning a clean WASM sandbox for this other call is something that was optimized a bit and will get optimized even more in the future. That should not be a reason to not do that."*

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

- What do we think of a pattern for capability management DNA which applies capabilities to *other* DNAs?
- Can you have an agent key which no single person has access to? NO.
    - Can you generate a capability token for a non-agent identity?
        - Can you generate arbitrary capability tokens on the fly & validate them by hand within a zome callback?
- How is validation for links deferred until the source entry is present?
    - Could the same logic be used from the HDK layer to defer an update until dependant pieces of data have been written?
- How will 'UI DNA packages' work? What will be involved in releasing Holochain apps with no DNA backend which connect to *other* installed DNAs?
- What will configuring an app like a HoloREA installation look like to the end-participant; regarding the need for so many bridge configurations?
- How will data migration look when upgrading an hApp? What is the usability cost to the end-participant?
- How can one bridge an arbitrary number of networks which all provide the same functionality trait?
- What's the best way of implementing general-purpose data lookups by network hash / entry hash?
    - How do I call a remote DNA by network hash rather than bridge ID?
- Is it possible to create a capability token and lock it up within a DNA somehow, so that it can *only* be used in operations that are triggered by the DNA (rather than triggered directly by an agent)?
- Are validation callbacks allowed to `call`? If not- what if there was a system trait (even a compiler-enforced one?) that indicated that a DNA method was read-only?













## Core module breakdown

These are the set of modules deemed to be necessary to implement a general-purpose REA economic coordination network that can fulfil the most common real-world use-cases.




### Agent relationships

<!-- I'm not too worried about these right now; Holochain needs to provide for them anyway -->

We suspect that the Holochain team might want to provide for this functionality, but aren't sure what the name for that is or where to look for it. The REA team also have [a very flexible model](https://github.com/valueflows/vf-graphql/blob/master/lib/schemas/agent.gql#L185) for managing agent relationships that has worked well in real projects. Most of the organisational management stuff we've seen on Holochain so far has been based on rigid predefined hierarchical relationships between entities.

#### Description / rationale

A common use-case in REA networks is to have application-specific behaviour in other modules coded to respond to different types of *AgentRelationship*s. For example, a *Person* who is a `member` of an *Organisation* may have special privileges that non-members do not.

It seems ideal to split this module into two zomes- one for managing agent relationships and another for managing group configurations.

**The agent relationships zome** deals with *People*, *Organisation*s and recording the *AgentRelationship*s between different entities- nothing further. It manages the governance system of a participant's collaboration space. Having a separate **framework zome** to record this information allows for organisational structures to be experimented with and evolved more easily, without requiring the logic for managing the permissions stemming from such structures to be replicated in each module.

It may be accessed via other modules to perform access checks; though it is more likely that such access checks would reference their local Holochain capability register rather than data in other modules.

> @fosterlynn: I wonder if it should be Person:Profile/Persona 1:M, or 1:1, or just the Profile is the Person and we handle equivalence in the vocabulary somehow?
>
> @pospi: That might be a question for [@philipbeadle](https://github.com/philipbeadle)- will tag him!

**The capability management zome** manages sets of zome capabilities across (and beyond) the REA suite of apps. For example- there is related functionality for querying REA `Fulfillments` on both the *'observation'* and *'planning'* **framework DNAs**. A typical *'genesis sequence'* for an REA-based Open Value Network might be to deploy one of these 'master' capability management networks which in turn would install a set of dependent **framework DNAs** based on one's initial configuration options (chosen from a bundled UI).

It would also assign a set of initial capability grants to the agent deploying it, which that agent would then be free to delegate or share with other agents. The role played by a participant undergoing this process is very much one of the systems administrator.

We probably want this module to orchestrate permissions and bridging for agents who join & leave managed groups, and filter those permissions down through the connected / deployed networks via way of capability grants. In implementing this we may want a split- one zome for the governance processes & agent relationships, another for applying REA-specific capabilities to the rest of the network. The latter would be reusable with other governance frameworks, the former would not. Capabilities (and access control logic) are always local to each module- to modules other than *agent relationships*, the agents who interact with them are all just anonymous people who happen to have permission to do certain things.

**API compatibility patterns**

The expected parameters needed to allow for delegated authority are detailed [in this Github issue](https://github.com/holo-rea/holo-rea/issues/9) but the details are pending decisions to be made by the HDK core team.

**Further reading**

- https://pad.disroot.org/p/group-agents
- https://pad.disroot.org/p/how-group-agents-work

#### Bundled UIs

- Network deployment wizard
- Network connections management
- Administration dashboard for configuring organisational structure and permissions (capability grants)
- Visibility of managed networks and the users whom have access to various capabilities within the network

#### Dependencies

- [Ontology modules](#ontology) for referencing agent & relationship classifications
- [Links](#links) DNA may be needed to extend network management functionality 

#### Collaborators

[@thedavidmeister](https://github.com/thedavidmeister) has been leading discussions on group-related functionality as it relates to Holochain's capability-based access control and has useful insight for anyone aiming to implement such behaviour. It seems certain that any delegated authority patterns will need to access the Holochain capabilities API in order to achieve their goals; and this API has not yet stabilised at the time of writing.

As such, it is recommended that development of this module be postponed until an appropriate implementation architecture becomes clear, and that extensive consultation with the Holochain core & HDK teams is undertaken prior to starting any development.

- **Status:** on hold




### Specification

#### Description / rationale

This module is provided to manage the *ResourceSpecification*s which define the behaviour of various categories of *Resource*s, *Unit* types for measuring resources, and *Action*s which define the behavioural characteristics of different *Event*s.

*(\*Note: in almost all cases, the default hard-coded actions are all that is needed.)*

Keeping this module separate from the recipe creation behaviours allows for a more refined data sharing approach than if the two were combined. Such specifications need to be referenced in other modules when identifying resources & events (eg. [observation](#observation) & [planning](#planning)), as well as in flow planning workflows like [recipe creation](#recipe). It is also likely that they can be integrated with [registry](#registry) functionality in order to intelligently discover and manage the ontological relationships between data from different networks.

*ResourceSpecifications*, *Units* and *Actions* are tightly coupled since they form the core *'signal'* grammar found within each collaboration space (where ValueFlows is the *'carrier'* grammar which transmits the signal). As such, it makes sense to have these attributes encapsulated within the same module in order that other DNAs which need to know about the semantic cartography of networks can query them.

Being able to have globally accessible deployments of this module which come with preconfigured records that can be copied into localised module configurations seems like a worthwhile goal. For example, we could publish every measurement unit in the [QUDT vocabulary](http://www.qudt.org/pages/QUDToverviewPage.html) into a QUDT specification DNA and groups who are setting up new installs could pick a starting set of measurement units from a list.

#### Bundled UIs

- Administrative configuration interface for managing available resource & action types, as well as any supporting ontological bindings which may assist with interpreting a collaboration space's data records.
- UI for importing knowledge definitions from other DNAs.

#### Dependencies

- May have a dependency on [agent relationships](#agent-relationships) functionality for managing access, or may simply be administered by a participant in a 'sysadmin' type role.
- [Ontology modules](#ontology) for referencing related classification data

#### Collaborators

- **Code:** to be implemented as part of [HoloREA codebase](https://github.com/holo-rea/holo-rea)
- **Community:** https://chat.holochain.org/appsup/channels/holorea-contributors
- **Status:** unstarted

> @fosterlynn: I'm in the process of trying a bit of untangling on `ResourceSpecification` and the resource classification references, triggered by reading some recent McCarthy doc. Like the distinction should be does it "typify" or "group" the resource.  Typify is 1 and is the definitive specification of the resource, group would allow multiples and be used for searching, matching, etc.  Also what you wrote is making me think about the possibility of separating `ResourceSpecification` and something like `RecipeResource`.  This is because most of the properties that are part of `ResourceSpecification` are there because they are needed for the recipe.





### Observation

#### Description / rationale

This is the 'bottom' layer of the REA vocabulary and serves to record participant's observed details about the real world into an economic ledger. It includes:

- *EconomicResource*s (the 'things' in the economy) & *EconomicEvent*s (which track when *EconomicResource*s are manipulated by *Agent*s)
- *Transfer*s (which combine *EconomicEvent*s to move resources between *Agent*s)
- *Process*es (which change input *EconomicResource*s into different outputs)

#### Bundled UIs

- Supply chain provenance & resource tracking apps
- Inventory management

#### Dependencies

- *observation* `isPlannedWithin` zero or more *planning* modules:
    - An `EconomicEvent` may `fulfill` some `Fulfillment`
    - An `EconomicEvent` may `satisfy` some `Satisfaction`
    - A `Process` may be `plannedWithin` some `Plan`
    - A `Process` may have `Intent`s to undertake it recorded against its inputs & outputs
    - A `Process` may have `Commitment`s claimed against its inputs & outputs
    - A `Transfer` may explicitly log `Commitment`s to 'give' & 'take' the resource
- *observation* `isGovernedBy` zero or more *agreement* modules:
    - `EconomicEvent`s may be recorded `under` some `Agreement`
    - `EconomicEvent`s are a `realizationOf` some `Agreement` if they help to complete it
- *observation* `hasClaimsMadeBy` zero or more *claims* modules:
    - A `Claim` may be triggered by a previously logged `EconomicEvent`
    - `Claim`s may be `settledBy` any newly created `EconomicEvent`s
- *observation* `isDesignedBy` zero or more *recipe* modules:
    - A `Process` may be `basedOn` some `RecipeProcess`
- Observation data may be mixed and matched between different networks (eg. a process completed partially within different organisational scopes)
    - Observation data may be 'broadcast' to other linked networks at the discretion of each participant in each action, with automated ontological translation of fields
- [Specification](#specification) modules for referencing shared resource specifications, measurement units and action types
- [Ontology modules](#ontology) for referencing resource & process classifications
- [Location mapping](#location-mapping) to link observations & resources to physical locations

> @fosterlynn: I don't think the need for data 'broadcast' between networks is a real one.  If there is no organizational scope, then it will be done by different agents without considering themselves a team or project or whatever.  But I think mostly there will be an organizational scope, and every agent working on a process will have some relationship with that organization.  But, probably needs some discussion and an example, I may be wrong.

#### Collaborators

- **Code:** https://github.com/holo-rea/holo-rea/tree/master/happs/observation
- **Community:** https://chat.holochain.org/appsup/channels/holorea-contributors
- **Status:** in progress





### Planning

#### Description / rationale

The middle layer of REA is `planning`, which allows *Agent*s to map out future events & processes and coordinate their actions toward completing them. It includes:

- *Intent*s (a specification by an *Agent* that they desire some action to occur in future)
- *Commitment*s (an acknowledgement by an *Agent* that they have agreed to perform some action)
- *Satisfactions* (to record when *Commitment*s or *Event*s have contributed towards an *Intent*) & *Fulfilment*s (to record when *Events* have contributed towards completing *Commitment*s)
- There are also some experimental structures such as *Plan*, which allows *Agent*s to group related *Event*s, *Commitment*s, *Process*es etc into logical units for managing.

Note that not all organisations use *Intent*s - if an organization plans with no need to seek matches for *Intent*s because the committing agents are pre-agreed, then planning can be done with just *Commitment*s.

The *planning* module will be often used with the *observation* module for operational apps, as most organizations combine these functions, planning their work then recording the actual work.  The *planning* module could be used by itself for such applications as intent matching, budgeting, etc.

> @fosterlynn: Yeah, I wonder if intent matching, or more so budgeting, should be separate apps. Part of why I say that is that separate apps exist for those things now out in the world.  Might depend on architectural considerations.  It is probably more in the logic than the underlying data model.

#### Bundled UIs

- Project management
- Work logging & time tracking
- Skills marketplace (*Intent* matching functionality)

> @fosterlynn: There will be other kinds of intent publishing and matching than skills.  Also it will be for stuff, think classified "ads" (for lack of a better word atm), or even most of e-commerce.
>
> @fosterlynn: I have also wondered if it makes any sense to split transfer/exchange and process/produce into different apps.  There are a lot of apps that are for exchange, but don't want to do any production.  Don't know the answer.
>
> @pospi: like what you're thinking on all of the above. I haven't listed "marketplace" as a UI in any DNAs yet since I was thinking that marketplaces might be domain-specific third-party DNAs which connect to the related networks they're brokering between to add the intent matching functionality there. But you're right, we also need that as a UI somewhere in this mix so there's a built-in one for participants based in the same collaboration space. And we can pull that same UI into higher-order marketplace components we might build down the track for easily connecting economic networks via resource exchanges.

#### Dependencies

- *planning* `isObservedWithin` one or more *observation* modules:
    - `Commitment`s and `Intent`s are linkable as the input / output of a related `Process` or `Transfer`
    - `Commitment`s may be `fulfilledBy` an `EconomicEvent`
    - `Intent`s may be `satisfiedBy` an `EconomicEvent`
    - `Plan`s can be linked to `Process`es which describe what work must be undertaken to complete the plan
- *planning* `isGovernedBy` one or more *agreement* modules:
    - `Commitment`s & `Intent`s may be recorded `under` some `Agreement`
    - `Commitment`s are a `clauseOf` some `Agreement` if they help to complete it
- *planning* `isCoordinatedWithin` one or more *proposal* modules:
    - An `Intent` may be `publishedIn` a `Proposal`
- Planning data may be mixed and matched between different networks (eg. a process completed partially within different organisational scopes)
    - Planning data may be 'broadcast' to other linked networks at the discretion of each participant in each action, with automated ontological translation of fields (eg. broadcasting *Intents* to skill & resource marketplaces)
- [Specification](#specification) modules for referencing shared resource specifications, measurement units and action types
- [Ontology modules](#ontology) for referencing resource & process classifications
- [Location mapping](#location-mapping) to link observations & resources to physical locations

#### Collaborators

- **Code:** https://github.com/holo-rea/holo-rea/tree/master/happs/planning
- **Community:** https://chat.holochain.org/appsup/channels/holorea-contributors
- **Status:** in progress





### Recipe

#### Description / rationale

The 'top' layer of the ValueFlows vocabulary provides functionality for complex process templating, improvement and experimentation. This includes:

- *RecipeProcess* (for declaring that a certain *Process* should be carried out as part of a larger task)
- *RecipeFlow* (for indicating what type of *Event*s need to happen via their intended *Action*s & *ResourceSpecification*s)

> @fosterlynn: and per above, most of ResourceSpecification properties.

Thus, this module provides an ability to create repeatable "blueprints" from planning & events undertaken in 'lower' modules, as well as deploying patterns to follow in the form of *Intent*s, *Commitment*s & *Event*s in order to complete different tasks.

If an organization wants to plan from recipe (for repeatable production or business processes), then this module will be needed along with [planning](#planning). If an app provides standalone facility for open recipe creation, this module should be sufficient.

#### Bundled UIs

- Graphical value flow design interface for building recipes
- Interfaces for connecting & managing linked ontology data accessible in recipe authoring workflow

#### Dependencies

- [Specification](#specification) modules for referencing shared resource specifications, measurement units and action types
- [Ontology modules](#ontology) for referencing resource & process classifications

It is yet to be determined as to the appropriate coupling between *Recipe* modules and related [planning](#planning) & [observation](#observation) DNAs. It may make sense for a *planning* DNA to read the recipe definition directly from the DNA when creating a set of *Intents* & *Commitments* from recipe data; or alternatively, it may make more sense for the UI to pass the data through & perform some optional modifications on the way.

> @fosterlynn: I picture a frequent use case that people planning and working will use other people's recipes.  Open hardware designs kind of thing for example.  Also, once planning is done from a recipe it often happens that the plan has to be tweaked.  Once the plan is made, it is basically decoupled from the recipe, and does not know where it came from, except that is references "types" that are embedded in the recipe currently.  I also think I need to rethink a couple things in VF based on this, also referenced above - but for `ResourceSpecifications` /classifications as well as process classifications.
>
> @bhaugen: Depending on whether we want to do reactive replanning, and how we want to do it, the plan might need to access the recipe. The references to the "types" do couple the plan to the recipe, maybe sufficiently. If we allow multiple recipes for an output ResourceSpecification, we might need to know which one. But those considerations can wait until we have live user groups that want them.

#### Collaborators

[@pospi](https://github.com/pospi) has a strong interest in assisting with the development of the value flow design interface. See [valueflows/#507](https://github.com/valueflows/valueflows/issues/507).

- **Code:** to be implemented as part of [HoloREA codebase](https://github.com/holo-rea/holo-rea)
- **Community:** https://chat.holochain.org/appsup/channels/holorea-contributors
- **Status:** unstarted




### Appreciation

#### Description / rationale

A separate framework DNA for handling "gift economy" appreciation data. Allows for *EconomicEvents* to be loosely linked in appreciation for one another.

It is thought it best to keep this functionality in a separate module as it both isolates raw production observation data to its own module in [observation](#observation); and keeps contentious reciprocation logic isolated into a small decoupled unit that can be experimented with in different ways. It also allows for events recorded in different networks to be marked as appreciations for one another.

It should be noted that there are many differing views about how appreciations should be recorded in the gift economy&mdash; for example, some commentators believe that recording an acknowledgement transforms an act of gratitude into a transactional obligation.

#### Bundled UIs

- Perhaps a "gratitude dashboard" showcasing the giving in one's local economy, similar to [@utunga](https://github.com/utunga)'s [designs](https://github.com/utunga/thankful/raw/master/doc/images/thankyous_page.jpg) for [KinPesa](https://github.com/utunga/thankful/blob/master/doc/theory.md).

#### Dependencies

- *appreciation* `recordsAppreciationsFor` one or more *observation* modules:
    - `Appreciation.appreciationOf` some `EconomicEvent`
    - `Appreciation.appreciationWith` some `EconomicEvent`

#### Collaborators

We'd love to hear from anyone interested in building this functionality or in creating alternative implementations with different social considerations.

- **Community:** https://chat.holochain.org/appsup/channels/holorea-contributors
- **Status:** unstarted





### Claim

#### Description / rationale

A module which is perhaps the direct opposite of the appreciation module? Allows for participants to make a claim for future resources based on the occurrence of past events and some prior agreement. You could look at this as being part of the gift economy, or as subverting the gift economy by providing a facility for participants to demand payment for past gifts. The outcome depends on how the module is leveraged- especially when considering who has the ability to create such claims (ie. the intended recipient or the provider of the claimed resources).

Given the way this plays into the social dynamics of the gift economy and contributory economies it is left as a separate module so that it can be experimented with and deployed independently.

#### Bundled UIs

- Status dashboard allowing users to see the progress towards settling their open claims

#### Dependencies

- *claim* `isGovernedBy` zero or more *agreement* modules:
    - `Claim`s can be created `under` any previously created `Agreement`
- *claim* `isSettledBy` the events in one or more *observation* modules:
    - The recording of `EconomicEvent`s may trigger participants to create `Claim`s
    - Observed `EconomicEvent`s may `settle` the requirements of previously created `Claim`s

#### Collaborators

- **Code:** to be implemented as part of [HoloREA codebase](https://github.com/holo-rea/holo-rea)
- **Community:** https://chat.holochain.org/appsup/channels/holorea-contributors
- **Status:** unstarted



### Agreement

#### Description / rationale

A dedicated framework DNA for managing agreements between various actors allows for more fluid organising than if agreement data was bundled with any particular set of observation or planning data- participants can form agreements across organisational boundaries readily without needing to deliberate access permissions.

It also allows for more complex agreement processes or agreement records to be implemented in place of a basic no-frills agreement tracking module. For example, a [conversation for action](#conversations-for-action) module could generate its own agreement data and be used in place of this DNA; or it could be connected via a bridge and simply drive the management of agreement records rather than re-implementing them.

> @fosterlynn: I think this is a pretty loose part of VF and can use some work.  I suspect that others will take on complex agreement logic (including smart contracts).  What we do need in VF is something that acts as an "exchange", bundling commitments that are part of that exchange agreement.  Many other kinds of agreements (like say a value equation, but lots of other things) may be referenced outside of VF with "under".  Given all that, I'd recommend this should be pretty low priority.  Also note that the commitments that are part of an exchange (agreement) are all part of planning, possibly as simple as an order.
>
> @pospi: makes sense. I think it's good to have this super-simple form as part of the suite- simply so that we have a place to dangle something that semantically means 'agreement' in a note and tag some agents in it.

#### Bundled UIs

- View & inspect prior agreements with other participants and check on the progress of agreed work

#### Dependencies

- *agreement* `governs` one or more *observation* modules:
    - An `Agreement` may have `EconomicEvent`s recorded to track its progress
    - Any `EconomicEvent` may reference an `Agreement` that it is loosely a part of
- *agreement* `manages` one or more *planning* modules:
    - An `Agreement` may require that `Commmitment`s be logged to indicate that parties are prepared to carry out the required steps
- Likely depends on [agent relationships](#agent-relationships) in order to manage more complex agreements between groups of participants

#### Collaborators

- **Code:** to be implemented as part of [HoloREA codebase](https://github.com/holo-rea/holo-rea)
- **Community:** https://chat.holochain.org/appsup/channels/holorea-contributors
- **Status:** unstarted




### Proposal

#### Description / rationale

Proposals are a proposed addition to the ValueFlows spec which allows relating a series of *Intents* into a singular proposal to undertake some body of work. This may include specification of what the returns are intended upon carrying out the 'give' side of the work. 

Rationale for keeping this separate is much the same as for [agreement](#agreement)&mdash; namely, more fluid collaboration across organisational boundaries and an ability to experiment with alternative proposal creation & management workflows.

> @fosterlynn: Thinking about this, it is hard to imagine `Proposal` in a separate app from `Intent`.  But it might make sense if we can't duplicate schemas in different apps. I have general questions about technical constraints on modularizing by feature or use case vs modularizing by data.

#### Bundled UIs

- View & inspect prior proposals with other participants and check on the progress of agreed work
- Matchmaking features to locate proposals which may be of interest

#### Dependencies

- *proposal* `coordinatesActionsWithin` *planning*:
    - A `ProposedIntent` may `publish` any `Intent` considered part of the proposal

#### Collaborators

- **Code:** to be implemented as part of [HoloREA codebase](https://github.com/holo-rea/holo-rea)
- **Community:** https://chat.holochain.org/appsup/channels/holorea-contributors
- **Status:** unstarted





### Ontology

#### Description / rationale

A robust ontology system for defining the classifications of *Event*s, *Resource*s, *Process*es & *AgentRelationship*s is **of utmost importance** when considering implementing a ValueFlows app. Essentially, defining your own terms here means you're making it harder for other economies to integrate with yours (eg. if you have two different ontologies with ideas about "tomatoes", you are going to have to translate between those two types of *Resource* classifications when managing interactions between them. If they are the same, it already works without effort).

It seems sensible that the `ontology` service always be deployed as a separate isolated DHT. It also likely makes sense that every existing semantic web ontology be deployed as its own DNA, and that these be global public services which anyone can join and help to distribute.

An added benefit we get when using Holochain for ontological storage is versioning of ontology data, which we don't get with the current web. With Solid, for example, if the person hosting an ontology you're referencing decides to change it you have no visibility of this and can't do anything about it (unless they provide a Linked Data Notifications service, you have subscribed to it, and you have setup your own storage / logic to manage updates).

> @fosterlynn: That's a big benefit if mostly true.  It makes me nervous though in terms of keeping things in sync.  But I don't have any real opinion on it yet.  If we just use the web, where does that happen in the architecture?
>
> @pospi: versioning? It wouldn't- we'd just be 

#### Bundled UIs

- Semantic data explorer, similar to eg. [TopIncs](https://www.topincs.com/SemanticCartography)
- Ontology mapping capabilities for authoring translations between networks (perhaps stored in separate DNAs)

#### Dependencies

None.

#### Collaborators

Despite the importance of this feature it is a low priority for the HoloREA dev team, who need to focus on the core ValueFlows system first. Appropriate emphasis on the importance of good ontological choices should be made at every available opportunity when assisting app developers with the creation of ValueFlows systems. We acknowledge that this is a far from perfect solution, and that developers are lazy. Some mess is bound to occur which will have to be resolved when proper stringent ontological frameworks are in place... but hey, it's an imperfect world and this is the nature of software. In the meantime developers should simply reference existing semantic web ontology terms via their absolute HTTP URLs. 

Good places to start searching for common vocabs are https://lov.linkeddata.es/dataset/lov and http://linkeddata.org/data-sets.

- **Status:** unknown, though some work likely exists




### Registry

#### Description / rationale

Some public registry of all REA-based networks is also likely to be needed. This would be similar to the "hApp of hApps"- kind of like an app store.

In addition to registering networks for discovery, it will likely also need to contain some metadata about the various networks to assist new groups in integrating. This includes, but is not limited to:

- The ontologies that each network uses to describe its resources, events & processes. In other words, the language spoken within the network.
- Expectations for how other networks may integrate (which types of records are considered to be useful in marketplaces, for example).

Further details will be uncovered naturally as development progresses.

#### Bundled UIs

- Network index showcasing and describing the economic activity of every publicly registered HoloREA collaboration space.
- Master value flow explorer allowing traversal of resource flows between networks.

#### Dependencies

- May depend on a [link indexing DNA](#links) for discovering connections between networks.
- Likely depends on the [specification](#specification) DNAs from different networks in order to discover resource & action types.
- Will probably also depend on the [observation](#observation) and [planning](#planning) DNAs from other networks in order to explore and make visible their flow data.
- Depending on the amount of detail desirable in the master flow explorer UI, could bridge to yet more apps to (for example) show the status of agreements between networks by accessing an [agreements](#agreements) DNA.

#### Collaborators

[@pospi](https://github.com/pospi) has a strong interest in assisting with the development of the value flow explorer UI. See [valueflows/#507](https://github.com/valueflows/valueflows/issues/507).

- **Code:** to be implemented as part of [HoloREA codebase](https://github.com/holo-rea/holo-rea)
- **Community:** https://chat.holochain.org/appsup/channels/holorea-contributors
- **Status:** unstarted













## Specialised module breakdown

There are some specific use-cases that consumers of the HoloREA framework will likely want solved in some particular scenarios. Good examples are environments that require more legal rigour around agreement management procedures, repudiation and accountability.




### Conversations for Action

#### Description / rationale

*[Conversations for Action](https://valueflo.ws/introduction/cfa.html)* is a framework which describes a simple state machine to model the process of *Agent*s coming to agreement about a task to be performed or trading of resources. This is useful in situations where insight into the current progress of creating an agreement is needed. VF intends to also extend this for multi-party agreements.

Though not defined yet in ValueFlows, the intention of the module in VF terms is to enable *Agent*s to agree upon the *Commitment*s they will make together in order to satisfy an *Intent* or *ExchangeAgreement*. We feel the best way to implement this is in a decoupled fashion such that the input flows are referenced by ID.

Further reading:

- https://github.com/valueflows/forum.valueflo.ws/issues/131

#### Bundled UIs

- Interfaces for viewing current agreements being attempted and progressing through the CFA process.
- Differs from standard conversational UIs by the addition of controls for managing the internal CFA state machine.

#### Dependencies

- Could be coupled with a [threaded conversations](#threaded-conversations) module in order to not reinvent the wheel and keep the human-readable conversation data separate to the CFA machine status.
    - Possibly has advantages in discoverability;
    - Possibly disadvantages in being able to see the conversation outside CFA context (may lead to participants breaking association between ongoing dialogue and CFA status).

#### Collaborators

[@bhaugen](https://github.com/bhaugen) has a strong interest in consulting on development of this functionality with anyone who is interested in the implementation.

- **Status:** unstarted





### Compositional smart contracts

#### Description / rationale

These will be a useful component in many cases where legal enforceability is desired to hold an agreement in place.

Further reading:

- https://www.microsoft.com/en-us/research/publication/composing-contracts-an-adventure-in-financial-engineering/?from=http%3A%2F%2Fresearch.microsoft.com%2Fen-us%2Fum%2Fpeople%2Fsimonpj%2Fpapers%2Ffinancial-contracts%2Fcontracts-icfp.htm
- https://www.academia.edu/2667600/Compositional_contract_specification_for_REA
- http://www.itu.dk/people/kasper/REA2004/pospapers/KasperOsterbye.pdf

#### Bundled UIs

TBC.

#### Dependencies

TBC.

#### Collaborators

[@tommycp3](https://github.com/tommycp3) and [@seajones7](https://github.com/seajones7) have both expressed a wish to see this module developed.

- **Status:** unstarted





### Legal dispute resolution

#### Description / rationale

A useful component for any collaboration spaces coordinating loosely-trusted parties who may require help in solving disputes from time to time.

#### Bundled UIs

TBC. [@tommycp3](https://github.com/tommycp3) to provide based on participant requirements.

#### Dependencies

TBC.

#### Collaborators

[@tommycp3](https://github.com/tommycp3) is working on this module along with collaborators at [NXT.Legal](https://www.nxt.legal/).

- **Status:** undergoing initial research & design









## Dependent module breakdown

These are lower-level modules which are not considered part of the HoloREA components, but are necessary building blocks in order for an REA-based collaboration space to function.



### Personas

#### Description / rationale

The standard Holochain 'Personas & Profiles' hApp should be used to manage an REA agent's profile data- limited to name, image, email address, primary location & other basic fields. No bespoke logic is needed, the app services all needs via its detailed 'fieldspec' API.

#### Bundled UIs

- Profile pages for editing one's own details in the REA ecosystem directory

#### Dependencies

None.

#### Collaborators

[@philipbeadle](https://github.com/philipbeadle) is currently leading this project as of July 2019.

- **Code:** https://github.com/holochain/personas-profiles
- **Community:** https://github.com/holochain/personas-profiles/issues
- **Status:** open beta in tandem with HOLO testnet




### Links

#### Description / rationale

An external "link visibility network" for broadcasting links between HoloREA (and other) networks. Such a network becomes very important in achieving one of the [ultimate goals](https://medium.com/holochain/holochain-reinventing-applications-d2ac1e4f25ef) of Holochain&mdash; essentially, an ability to discover new content from neighbouring networks and click-to-install specific user interface applications for interacting with it.

Having a public broadcast space for linked REA data also plays a role in ensuring strong ethics and accountability in the value flow models used by different groups. REA itself has no particular ideological leanings, and it is accepted that 'improper' use of REA datasets may arise&mdash; not only can recordings be compromised but the resource flows depicted may omit important details and paint a more sustainable picture than the reality, especially when considering waste or pollution flows. The solution to combat this is visibility of links *entering* such an obfuscated network- this allows participants to spin up 'observation' DNAs around the offending data and 'fill in' the blanks with crowdsourced corrections and additions.

The most likely applicable format for the data in this module is the [XDI standard](https://en.wikipedia.org/wiki/XDI)- many fields of which can be filled in by the Holochain platform request context.

#### Bundled UIs

- Something as detailed in [@lucksus](https://github.com/lucksus)' ultimate goals linked above; probably similar to [Noomap](http://iwg.life/s7foundation/) in appearance and functionality.

#### Dependencies

- The [hApp Store](https://github.com/holochain/hApp-Store) is needed to provide on-demand installation functionality

#### Collaborators

[@lucksus](https://github.com/lucksus) is very interested in assisting with development of this module.

- **Community:** https://chat.holochain.org/appsup/channels/dev-cross-dna-links
- **Status:** unstarted




### Location mapping

#### Description / rationale

Many records in ValueFlows reference a location where something occurred or was located. It makes sense to keep such locations in a separate module such that they can be shared between other modules easily. It also makes sense to have external parties collaborate in such mapping activities in order to facilitate sharing and discoverability of new locations. We also want to provide for groups which share location data with different expectations of privacy- achievable by allowing multiple location databases to reference other network spaces.

#### Bundled UIs

- Map interface for authoring and exploring geospatial datasets (no proprietary UI frameworks preferred- use [Leaflet](http://leafletjs.com/) & OpenStreetMap instead of Google Maps!)
- Ability to share and collaborate on mapping efforts.

#### Dependencies

None.

#### Collaborators

[@vanarchist](https://github.com/vanarchist) has been working on a module which uses geoJSON for location data. It uses geohash to group points into buckets to reduce DHT hotspots.

- **Code:** https://github.com/vanarchist/holochain-point-of-interest
- **Community:** ?
- **Status:** unknown (contact author)




### File uploads

#### Description / rationale

Utility zome- most components are going to want such functionality. Integrators will also want an ability to have a mixture of different file repository networks, with different levels of trust extended to collaborators.

#### Bundled UIs

- File manager for accessing, searching and viewing all files

#### Dependencies

- May depend on an [indexing DNA](#indexing) for fulltext search capability over document content.

#### Collaborators

Official Holochain project, originally started by [@RyanHow](https://github.com/RyanHow).

- **Code:** https://github.com/holochain/file-storage-zome
- **Community:** https://chat.holochain.org/appsup/channels/app-file-storage
- **Status:** in progress




### Indexing

#### Description / rationale

Similar to the [Holodex](https://github.com/holochain/holodex) written for the Holochain Go prototype. It may be highly advantageous to have a plug-and-play module that can provide high-performance search capabilities over data from other networks so that such functionality does not have to be written within the source DNA each time.

#### Bundled UIs

- A powerful search interface similar to LogStash or GrayLog which redirects to the appropriate app for interacting with matched content.

#### Dependencies

None.

#### Collaborators

[@willemolding](https://github.com/willemolding/) has expressed an interest on working on this app and essentially packaging up [holochain-collections](https://github.com/willemolding/holochain-collections) for easy integration in other DNAs.

- **Community:** https://chat.holochain.org/appsup/channels/dev-collections
- **Status:** various experiments ongoing




### Threaded conversations

#### Description / rationale

Pretty much every piece of data in REA needs an ability for participants to comment on it, negotiate & generally discuss things. An abstract "comments" module could easily service this functionality with the correct architecture.

#### Bundled UIs

- Conversation dashboard; something like an email client for checking your messages and responding to posts

#### Dependencies

None.

#### Collaborators

[@pospi](https://github.com/pospi) has already started work on this as a learning exercise, but it has been decided that their efforts are better spent on stewarding HoloREA. The code is being used in [Hylo's backend](https://github.com/Hylozoic/hylo-holo-dnas) reliably. Module needs to be taken over for stewardship elsewhere. *([@lorenjohnson](https://github.com/lorenjohnson)? Perhaps collaboration with [@forcize](https://github.com/forcize), [@delroh](https://github.com/delroh), [@nmitch17](https://github.com/nmitch17) of Humm?)*

- **Code:** https://github.com/pospi/holo-threaded-comments/
- **Community:** https://github.com/holo-rea/ecosystem/issues/1 (awaiting adoption)
- **Status:** prototype














## UI framework

An important part of the roadmap is migrating all the UIs building Holochain apps toward using GraphQL to interface with the DHT. This enables composition of multiple ValueFlows applications at the UI layer, including implementations authored on other platforms (such as Scuttlebutt and ActivityPub). To quote the OAE description: the goal is to make experimenting with "transparent, democratic, and decentralized organizing" as frictionless as possible.

Some effort needs to be put in to align us all on common UI patterns and reusable UI kits. With so many efforts underway it is hard to know who should take the lead on this.

That aside, all ValueFlows-based apps (Holochain, Scuttlebutt, ActivityPub / Solid & Django) are converging on the [vf-graphql](https://github.com/valueflows/vf-graphql/) specification for their API bindings. Building to this standard will ensure that any UI components created for VF apps can be pulled into other systems and correctly link up to other backends with zero coding or reconfiguration needed.

Listed in order of start date:

- [Open App Ecosystem](https://github.com/open-app/)
- [Open Cooperative Ecosystem](https://opencoopecosystem.net/)
- [REA-app](https://github.com/django-rea/rea-app/) (abandoned, but useful stuff to pull out)
- [Hylo-redux](https://github.com/Hylozoic/hylo-redux)
- [Holochain UI](https://github.com/holochain/holochain-ui/)
- [Shroom](https://github.com/ivanminutillo/shroom/)

See also https://github.com/valueflows/vf-apps.

### UI collaboration

Another thing to note about UIs is that most groups seem to be focused on React. It may be time to move past this into W3C standard web components; so that UI kits can be used in vanilla JS apps as well as React, Angular, Polymer or anything else a developer might choose to create a UI with. [Svelte](https://svelte.dev/) or [Stencil](https://stenciljs.com/) could be appropriate technology choices; but support for Flow or TypeScript, as well as the difficulty of integrating routing & GraphQL UI components, needs to be explored further.

- **Community:** https://chat.holochain.org/appsup/channels/dev-user-interface
