This is an attempt to put to paper all of the various groups & projects interested in REA accounting on Holochain, specifically the HoloREA project (and the [ValueFlows](http://valueflo.ws/) protocol on which it is based).

The intention for this document is for it to be a foundation and a starting point for further clarification. I *have* made assumptions. I *will* be misrepresenting things. I *might* be putting you on the spot. Your job, as the reader, is to edit this page and correct me where I'm wrong (;

May this lead to better communication, tighter collaboration, and beautiful outcomes for all.

\- [@pospi](https://github.com/pospi), April 2019

*(Incidentally, I'm not sure of the correct location to file this so it may move; but I'll keep a link to the new content here if it does. [@thedavidmeister](https://github.com/thedavidmeister), [@willemolding](https://github.com/willemolding), [@philipbeadle](https://github.com/philipbeadle) or anyone else who may have strong feelings about a better place for this- please feel free to copy it into an appropriate location within the Holochain project wiki or elsewhere.)*



<!-- MarkdownTOC -->

- [Organisations with an interest in this work](#organisations-with-an-interest-in-this-work)
- [Copyright, IP and license holding](#copyright-ip-and-license-holding)
- [Status of the ValueFlows \(VF\) protocol](#status-of-the-valueflows-vf-protocol)
- [Modules in the REA API suite](#modules-in-the-rea-api-suite)
    - [`agent`](#agent)
    - [`group-agent`](#group-agent)
    - [`observation`](#observation)
    - [`planning`](#planning)
    - [`knowledge`](#knowledge)
- [Auxiliary API modules](#auxiliary-api-modules)
    - [`ontology`](#ontology)
    - [`registry`](#registry)
    - [`CFAs`](#cfas)
    - [Compositional smart contracts](#compositional-smart-contracts)
    - [Threaded conversations](#threaded-conversations)
    - [Location mapping](#location-mapping)
    - [File uploads](#file-uploads)
- [UI modules](#ui-modules)
- [UI apps](#ui-apps)
    - [inventory management](#inventory-management)
    - [exchanges & markets](#exchanges--markets)
- [Strategic summary](#strategic-summary)
    - [Required REA dependencies](#required-rea-dependencies)
    - [Module stewards](#module-stewards)
- [Next steps & path forward](#next-steps--path-forward)

<!-- /MarkdownTOC -->





## Organisations with an interest in this work

Will attempt to give a quick overview of the players (potential, committed and otherwise) in this arena. Please add github usernames, additional info, anything that you feel helps others in this group better understand your interests and milestones and connect with your team.

The github accounts & names I have tagged here are simply those I managed to locate / remembered to include, add more!



**[HoloREA](https://github.com/holo-rea/)** - [@pospi](https://github.com/pospi), [@sqykly](https://github.com/sqykly)

- two developers currently avoiding paid work to build this system; and hopefully creating future work for themselves in the process
- consulting with [@bhaugen](https://github.com/bhaugen) & [@fosterlynn](https://github.com/fosterlynn) on protocol & implementation ([Mikorizal Software](http://mikorizal.org))
- Bob & Lynn also collaborating with other open-source teams: [@Luandro](https://github.com/Luandro) on Scuttlebutt REA project, [@ivanminutillo](https://github.com/ivanminutillo) & [@mayel](https://github.com/mayel) on ActivityPub REA project, various others on forks of the original Django-based NRP, such as [LearnDeep Milwaukee](https://github.com/LearnDeepMilwaukee/valuenetwork), [FairCoop/Bank of the Commons](https://github.com/FreedomCoop/valuenetwork)
- providing development effort & expert advice



**[Commons Engine](https://commonsengine.org/)** - Jean Russell, [Ferananda Ibarra](https://github.com/Ferananda), Emaline Friedman

- goals: build digital commons & bootstrap the Holochain app ecosystem, incubate projects, create communities of practice, asset-backed cryptocurrency and measurement infrastructures for Impact
- working on legal structures & novel licensing to protect IP ownership for Holochain apps; see the [Cryptographic Autonomy License](https://medium.com/holochain/understanding-the-cryptographic-autonomy-license-172ac920966d)
- interested in providing ongoing financial support to developers working on commons projects, especially "meta-level" projects for the ecosystem
- holding a cohort of Regenerative Agriculture projects that include supply chain apps as well as self-management and operations for food systems


**Peer7** - [@seajones7](https://github.com/seajones7), [@dukejones](https://github.com/dukejones)

- goals: build the resource economy, fix the soil
- REA-powered market-maker that isn't beholden to corporate politics. Legal entity to protect IP. Aims to use the Cryptographic Autonomy License, [Peer Production License](https://wiki.p2pfoundation.net/Peer_Production_License) or similar to safeguard IP. Looking to La Via Campesina as benchmark of board calibre.
- **DirectHarvest** is current project in the works: P2P market maker for natural resources. Structured as a for-profit C-corp. **Peer7** will license software to **DirectHarvest** via one of the above licenses. [@dukejones](https://github.com/dukejones) currently on board as lead developer, working on upgrading UI to GraphQL for eventual migration to HoloREA backend.
- future project lined up with Mwamba Mining (Gold industry)
- primarily interested in `planning` & `observation` layers
- currently contributing future financial support by way of **DirectHarvest** equity
- interested in lending immediate financial support but unable to make this work yet
- will provide development assistance once current client/server backend has been launched


**[Metavents](https://www.metavents.com/)** - [@metavents](https://github.com/metavents) [@samboyall](https://github.com/samboyall)

- goals: make events sustainable and a force for social good
- creating an event management and disaster recovery platform (the two areas are basically attacking the same problems)
- interested in all layers of the ValueFlows stack, especially `knowledge` & `planning`
- interested in lending financial and development support


**[Humm.earth](https://humm.earth/)** - [@cosnick](https://github.com/cosnick), [@belindanoakes](https://github.com/belindanoakes), [@nmitch17](https://github.com/nmitch17), [@forcize](https://github.com/forcize), [@delroh](https://github.com/delroh)

- goals: champion story as a driving force in the value creation process
- creating a publishing & storytelling platform. 
- distributed CMS and website builder
- Patreon-like funding mixin (currently talking to Colin and Peer7 about this)
- Creation economy and currency - tracking value and funding flows from intention to impact 
- currently working towards 3 month beta (basic blogging app), HoloREA / economy stuff comes after that
- working on legal frameworks, licensing and IP with our legal team and liasing with David Atkinson from Holochain. 
- primarily interested in `planning` layer & agreement-forming tools
- interested in lending development support when it becomes relevant, if necessary


**[Hylo](https://www.hylo.com/)** - [@lorenjohnson](https://github.com/lorenjohnson)

- goals: help communities self-organise
- creating an open-source community management and communication platform
- interested in using REA for resource sharing functionality
- mostly focused on `observation` layer for simple resource management functionality
- interested in contributing compatible modules at the UI layer
- hoping to be an early adopter / tester


**[bHive Bendigo](http://bhive.coop/)** - Ian McBurney, Clare Fountain

- goals: create economic empowerment tools for local communities (Bendigo, Australia)
- interested in using REA for resource sharing & coordination
- mostly focused on `observation` & `planning`
- hoping to be an early adopter / tester


**[BuildSort](https://buildsort.com/)** - [@RyanHow](https://github.com/RyanHow)

- goals: disrupt and open up the construction industry supply chain, make the process of planning and building more streamlined and less risky
- proprietary platform
- requirements for group agents & therefore extra interest in the `agent` module
- hoping to be an early adopter / tester


**[RedGrid](https://redgrid.io/)** - [@redgridone](https://github.com/redgridone)

- goals: create a sustainable alternative to Big Energy
- building distributed energy trading systems, using a mutual credit approach coupled with IoT to intelligently distribute energy across microgrids
- aiming to use REA to manage the accounting of energy flows
- specific interest in *Exchange* functionality
- hoping to be an early adopter / tester


**[WebCivics](https://au.webcivics.net/)** - [@mediaprophet](https://github.com/mediaprophet) [@webcivics](https://github.com/webcivics) [@webcivics](https://twitter.com/webcivics)

- goals: To re:define the knowledge economy, using a RWW [see notes](https://www.webizen.net.au/rww-some-solid-history/) based extensible ecosystems.  (seeAlso notes about [Design of a New Medium](https://www.webizen.net.au/about/the-design-of-new-medium/)
- To produce an international internet governance tenant designed to support 'web civics', as a foundation to the creation of an international knowledge banking industry.
- To Advance relevent W3C ( [IP POLICY](https://www.w3.org/Consortium/Patent-Policy-20170801/) ) / [IETF](https://www.ietf.org/) IEEE ( [example](https://standards.ieee.org/content/dam/ieee-standards/standards/web/governance/iccom/IC17-002-01_Di.pdf) royalty free standards & related policy infrastructure to improve support for the implementation of socioeconomic web-systems in a knowledge economy built upon human-centric ideals, as to protect 'freedom of thought', amongst the many considerations.

- To re:define the 'terms of work' in the knowledge economy ('knowledge work')

Interest in REA
 
- Interest in supporting the growth of the holochain community in hopes it will develop as to be a 'fit for purpose' technology constituent to far broader works.
- Interest in supporting works not currently employing RDF / OWL (SemWeb) methods to expand 'world-view' to be equipped as to support broader 'web-scale' implementation capabilities
- Interested in ensuring interoperability with broader RWW related standards based technology stack
- Interest in resolving issues relating to the implementation of energy-effective micro-payments infrastructure.

NOTE: Intellectual Property of works by @webcivics (inc. Trust Factory as registered in Australia) & @mediaprophet is controlled by [@ubiquitous](https://www.linkedin.com/in/ubiquitous/). Work on W3C and related open-standards environments shared pursuant to their IP Structures; Content on sites such as [webizen au](https://www.webizen.net.au/), google documents and similar shared on [Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/) with alliance based engagements (shared values) available for those interested.  Web Civics is dedicated to [Human Rights](https://www.un.org/en/documents/udhr/) and the articulation of [our principles](http://thecommonwealth.org/our-charter) as is in-part a foundation for our [Australian Way](https://vimeo.com/30416090)


## Copyright, IP and license holding

It is of really no consequence to the HoloREA team who develops which modules and who holds their IP, so long as the IP is sufficiently protected in the public domain and uses open and permissive licenses (any of the above-mentioned more cutting-edge ones should they emerge under favourable light in the OSS community; otherwise Apache or MIT).

For those groups already working on such legal protections, what is known about their efforts is detailed above. The hope is that some of these groups can collaborate and share learnings as they forge new territory into the legal system. In any case, the first one to get their ducks in order and offer something appropriate will likely become holder of the HoloREA IP.

[@artbrock](https://github.com/artbrock) tells us the Holochain Foundation could be used as a fallback copyright holder in the event of unforseen delays and complications, though it's stewarded by a loose handshake agreement.

The organisational nature of some groups has been denoted to best efforts in order to assist with the license reasoning process, though much is still unknown.

## Status of the ValueFlows (VF) protocol

The VF core vocabulary is an implementation of the [REA (Resource-Event-Agent) model](https://valueflo.ws/appendix/rea.html), along with several software experiments. But, the VF community **very much** want the input and questions of end-users interested in building applications which conform to the spec. The general rule with ValueFlows is that they do not do *'build it and they will come'*, and the roadmap of the protocol is mostly driven by application demand.

If there is something you are struggling to model that you believe is missing, it is recommended to file an issue in the [official repository](https://github.com/valueflows/valueflows/issues). Either you improve the standard or you learn how to model what you require and contribute documentation for others- win/win. To simply hang out and connect with the ValueFlows community or fire questions at them, their [Gitter chatroom](https://gitter.im/valueflows/welcome) is the best place to find them.

The standard is continually evolving, but the core is solid enough to depend upon on a release-by-release basis. One current effort is to tie off all loose ends and decide how things look in [GraphQL](https://graphql.org/)-land, as the project has been documented as RDF.

As mentioned in the HoloREA team summary, ValueFlows is a collaboration ongoing across many platforms, programming languages and systems. This necessitates some powerful tooling for keeping all efforts synchronised and compatible. That's what the [ValueFlows GraphQL reference](https://github.com/valueflows/vf-graphql/) is for- not just as a reference specification, but as a validator which can detect incompatibilities in any API aiming to work to the spec. The issues in this repo are the best indication as to the progress & readiness of the GraphQL version of the protocol. Note the potential & desire to [use the reference spec *as* the implementation](https://github.com/valueflows/vf-graphql/issues/8) where possible.

For many reasons GraphQL is becoming the de-facto standard for defining system boundaries, and all ValueFlows-related projects have been independently converging on this area. In the event that your backend system does not present a GraphQL API, creating a client-side adapter is [reasonably straightforward](https://github.com/holo-rea/holo-rea-proto/tree/9d9de6c/src/graphql-adapter) already and will only get easier.

This technology also provides a foundation for drop-in UI components which can be ported between systems as simple, lightweight modules *including all necessary backend logic*, without any code changes necessary to port between different backend platforms. This is why related efforts such as the [Open App Ecosystem](https://github.com/open-app/), [Open Cooperative Ecosystem](https://opencoopecosystem.net/) and [Holochain UI](https://github.com/holochain/holochain-ui/) are considered as "ValueFlows-compatible" software.

VF will also continue to maintain its RDF-based standard at its core.  And will add a json-schema reference based on the graphql reference.



## Modules in the REA API suite

*(...and possibly outside it.)*

Given Holochain's modular design philosophy, it is worth defining our current thinking around which distinct and independent modules should be created as part of our economic toolkit.  Note: This current thinking has not been validated in practice, so will likely evolve.

Zomes appear to us to be the most appropriate fundamental building block, as they can be combined into other DHTs or wrapped in some simple DNA config and deployed as DHTs of their own. This gives integrators the greatest flexibility in how they architect and deploy their own projects.

For those not familiar with the ValueFlows grammar, this next section can potentially act as your high-level introduction. Those who *are* familiar will note the migration of some concepts away from their expected module- in some cases there are architectural reasons for the placement of different record types which supercede the "expected" module assignment.


### `agent`

The `agent` module deals with *People*, *Organisation*s and the *AgentRelationship*s between different entities. In initial versions it may serve purely as a query gateway into the rest of the system- for example, providing functionality to search all the resources in an *Agent*'s inventory.

One common use of the `agent` module is to have application-specific behaviour in other modules coded to respond to different types of *AgentRelationship*s. For example, a *Person* who is a `member` of an *Organisation* may have special privileges that non-members do not.

### `group-agent`

An additional area of functionality to provide is that of group agent behaviours. [@bhaugen](https://github.com/bhaugen) has put up some thoughts [here](https://pad.disroot.org/p/how-group-agents-work) on how such agents must behave in regard to access control and authorisation; essentially the functionality comes down to being able to act on another agent's behalf (eg. a CMO being able to make media-related decisions on behalf of a company).

It is unknown whether this behaviour should be rolled into the `agent` module, or provided as a separate independent addon. As such, it is listed as `group-agent` since it is easier combined than separated.

### `observation`

This is the 'bottom' layer of the REA vocabulary and records observed details about the real world into an economic ledger.  This is the 'operational' layer. It includes:

- *Resource*s (the 'things' in the economy) & *Event*s (which track when *Resource*s are manipulated by *Agent*s)
- *Transfer*s & *Exchange*s (which combine *Event*s to move resources between *Agent*s)
- *Process*es (which change input *Resource*s into different outputs)
- The *ResourceSpecification*s which define the behaviour of various categories of *Resource*s, and *Action*s which define the behavioural characteristics of different *Event*s
    - *(note: logically present in `knowledge` layer, but need to be provided at this point in the system in order to avoid unnecessary coupling of `observation`)*

Any application implementing REA as operational software requires this module to function.

### `planning`

The next layer 'up' is `planning`, which allows *Agent*s to map out future events & processes and coordinate their actions toward completing them. It includes:

- *Intent*s (a specification by an *Agent* that they desire some action to occur in future)
- *Commitment*s (an acknowledgement by an *Agent* that they have agreed to perform some action)
- *Satisfactions* (to record when *Commitment*s or *Event*s have contributed towards an *Intent*) & *Fulfilment*s (to record when *Events* have contributed towards completing *Commitment*s)
- *ExchangeAgreement*s (which combine *Commitment*s to swap resources between *Agent*s)
- There are also some experimental structures such as *Plan*, which allows *Agent*s to group related *Event*s, *Commitment*s, *Process*es etc into logical units for managing.

Note that not all organisations use *Intent*s - if an organization plans with no need to seek matches for *Intent*s because the committing agents are pre-agreed, then planning can be done with just *Commitment*s.

The `planning` module will be often used with the `observation` module for operational apps, as most organizations combine these functions, planning their work then recording the actual work.  The `planning` module could be used by itself for such applications as intent matching, budgeting, etc.

### `knowledge`

The 'top' layer of the ValueFlows vocabulary provides functionality for complex process templating, improvement and experimentation. This includes:

- *RecipeProcess* (for declaring that a certain *Process* should be carried out as part of a larger task)
- *RecipeFlow* (for indicating what type of *Event*s need to happen via their intended *Action*s & *ResourceSpecification*s)

Thus, this module provides an ability to create repeatable "blueprints" from planning & events undertaken in 'lower' modules, as well as deploying patterns to follow in the form of *Intent*s, *Commitment*s & *Event*s in order to complete different tasks.

If an organization wants to plan from recipe (for repeatable production or business processes), then this module will be needed along with `planning`.  If an app provides a facility for say open recipe creation, this module should be sufficient.




## Auxiliary API modules

### `ontology`

Though it is listed as "auxiliary", a robust ontology system for defining the classifications of *Event*s, *Resource*s, *Process*es & *AgentRelationship*s is **of utmost importance** when considering implementing a ValueFlows app. Essentially, defining your own terms here means you're making it harder for other economies to integrate with yours (eg. if you have two different ontologies with ideas about "tomatoes", you are going to have to translate between those two types of *Resource* classifications when managing interactions between them. If they are the same, it already works without effort).

It seems sensible that the `ontology` service always be deployed as a separate isolated DHT. It also likely makes sense that every existing semantic web ontology be deployed as its own DNA, and that these be global public services which anyone can join and help to distribute.

An added benefit we get when using Holochain for ontological storage is versioning of ontology data, which we don't get with the current web. With Solid, for example, if the person hosting an ontology you're referencing decides to change it you have no visibility of this and can't do anything about it (unless they provide a Linked Data Notifications service, you have subscribed to it, and you have setup your own storage / logic to manage updates).

Despite the importance of this feature it is a low priority for the HoloREA dev team, who need to focus on the core ValueFlows system first. Appropriate emphasis on the importance of good ontological choices should be made at every available opportunity when assisting app developers with the creation of ValueFlows systems. We acknowledge that this is a far from perfect solution, and that developers are lazy. Some mess is bound to occur which will have to be resolved when proper stringent ontological frameworks are in place... but hey, it's an imperfect world and this is the nature of software.

Good places to start searching for common vocabs are https://lov.linkeddata.es/dataset/lov and http://linkeddata.org/data-sets.

We're looking to recommendations for what the best general-purpose ontologies for different classifications might be, for example http://www.productontology.org/ for *Resource*s. *([@fosterlynn](https://github.com/fosterlynn) if there are issues in VF for these, please link!)*


### `registry`

Some public registry of all REA-based networks is also likely to be needed. This would be similar to the "hApp of hApps"- kind of like an app store.

In addition to registering networks for discovery, it will likely also need to contain some metadata about the various networks to assist new groups in integrating. This includes, but is not limited to:

- The ontologies that each network uses to describe its resources, events & processes. In other words, the language spoken within the network.
- Expectations for how other networks may integrate (which types of records are considered to be useful in marketplaces, for example).

Further details will be uncovered naturally as development progresses.


### `CFAs`

*[Conversations for Action](https://valueflo.ws/introduction/cfa.html)* is a framework which describes a simple state machine to model the process of *Agent*s coming to agreement about a task to be performed.  VF intends to also extend this for multi-party agreements.

Though not defined yet in ValueFlows, the intention of the module in VF terms is to enable *Agent*s to agree upon the *Commitment*s they will make together in order to satisfy an *Intent* or *ExchangeAgreement*. We feel the best way to implement this is in a decoupled fashion such that the input flows are referenced by ID; however it may be necessary to include the `CFAs` module within the same DHT as the `planning` in order to validate that an agreement has been met before *Commitment*s can be made. Further investigation is needed.

Further reading:

- https://github.com/valueflows/forum.valueflo.ws/issues/131


### Compositional smart contracts

These will be a useful component in many cases where legal enforceability is desired to hold an agreement in place.

Further reading:

- https://www.microsoft.com/en-us/research/publication/composing-contracts-an-adventure-in-financial-engineering/?from=http%3A%2F%2Fresearch.microsoft.com%2Fen-us%2Fum%2Fpeople%2Fsimonpj%2Fpapers%2Ffinancial-contracts%2Fcontracts-icfp.htm
- https://www.academia.edu/2667600/Compositional_contract_specification_for_REA
- http://www.itu.dk/people/kasper/REA2004/pospapers/KasperOsterbye.pdf


### Threaded conversations

Pretty much every element outlined above needs an ability for users to comment on it, negotiate & generally discuss things. An abstract "comments" module could easily service this functionality with the correct architecture.

[@pospi](https://github.com/pospi) has already started work on this as a learning exercise in [holo-threaded-comments](https://github.com/pospi/holo-threaded-comments/), but it has been decided that their efforts are better spent on stewarding HoloREA. Thus, someone else needs to take on the responsibility of this work. *([@lorenjohnson](https://github.com/lorenjohnson)? Is there some existing work in Hylo's suite that its features could be merged into? Perhaps collaboration with [@forcize](https://github.com/forcize), [@delroh](https://github.com/delroh), [@nmitch17](https://github.com/nmitch17) of Humm? We should do a design session / issue thread to merge [@pospi](https://github.com/pospi)'s plans with your features.)*


### Location mapping

[@vanarchist](https://github.com/vanarchist) has been working on a [mapping module](https://github.com/vanarchist/holochain-point-of-interest) which uses geoJSON for location data. It uses geohash to group points into buckets to reduce DHT hotspots.

This is functionality we'll need that would make sense to be developed externally and integrated via cross-DNA linking logic.


### File uploads

[@RyanHow](https://github.com/RyanHow) has started on this at [file-storage-zome](https://github.com/holochain/file-storage-zome), and recently announced that it has official support from the HDK developers and will become a community effort (hence the repo location). Community hangs out in the [app-file-storage](https://chat.holochain.org/appsup/channels/app-file-storage) room on the Holochain Mattermost.


## UI modules

An important part of the roadmap is migrating all the UIs building Holochain apps toward using GraphQL to interface with the DHT. This enables composition of multiple ValueFlows applications at the UI layer, including implementations authored on other platforms (such as Scuttlebutt and ActivityPub). To quote the OAE description: the goal is to make experimenting with "transparent, democratic, and decentralized organizing" as frictionless as possible.

All these projects have embraced GraphQL and are moving towards drop-in compatibility via [the spec](https://github.com/valueflows/vf-graphql). Listed in order of start date:

- [Open App Ecosystem](https://github.com/open-app/)
- [Open Cooperative Ecosystem](https://opencoopecosystem.net/)
- [REA-app](https://github.com/django-rea/rea-app/) (abandoned, but useful stuff to pull out)
- [Hylo-redux](https://github.com/Hylozoic/hylo-redux)
- [Holochain UI](https://github.com/holochain/holochain-ui/)
- [Shroom](https://github.com/ivanminutillo/shroom/)

See also https://github.com/valueflows/vf-apps.





## UI apps

Beyond modules, there are also some fully-featured apps in the works which may have common characteristics and opportunities for re-use. There is some ongoing thought between [@pospi](https://github.com/pospi), [@ivanminutillo](https://github.com/ivanminutillo) and [@lorenjohnson](https://github.com/lorenjohnson) about how to structure UI toolkits, with the last documented thoughts between [@pospi](https://github.com/pospi) and [@ivanminutillo](https://github.com/ivanminutillo) [available here](https://github.com/django-rea/rea-app/wiki/UI-Component-Architecture).

*([@bhaugen](https://github.com/bhaugen) [@ivanminutillo](https://github.com/ivanminutillo) - please add feature breakdown of Shroom and any other planned apps that may provide general-purpose functionality!)*


### inventory management

A key aspect in many systems, even outside of the production & supply chain space. **Metavents** & **DirectHarvest** certainly both have inventory management capabilities planned as part of their suite of apps, and [@ivanminutillo](https://github.com/ivanminutillo)'s 'Shroom' app already has this feature.

There is likely much opportunity for cross-collaboration on UI kits.


### exchanges & markets

**DirectHarvest** is certainly centred on a market maker, but pretty much every other project is going to want one of these. They'll likely be developed for specific contexts, but some repeatable UI patterns leading to reusable UI components are also very likely to emerge.

Implementors should expect many different exchanges to integrate with their app's economy, provided they make good ontological choices. Indeed, this is where the compounded nature of these interlinked economic networks starts to shine- app users get extra reach for their requests and offers in neighbouring marketplaces for free. The role of exchange developers thus evolves, mostly becoming a case of performing ontological translation- stitching together the *Resource*, *Event* & *Process* categories from different economies so that they can be interchanged through a common gateway. And yes, marketplaces to request & offer assistance with carrying out *Event*s and *Process*es are as much a reality in these networks as resource markets.






## Strategic summary


### Required REA dependencies

There are certainly some components which can be considered as standard requirements likely to be used by most systems implementing REA-like functionality. These are listed below, along with the groups who (based on initial analysis) depend on different parts of the HoloREA framework for core functionality. It is presumed that pretty much everyone will need things like 'file upload' and 'comments'.

This matrix can help us to inform the relative priority and importance of different modules when scheduling milestones; and may provide clarity for organisations wondering where to place their development effort.

**Legend:**  
**X** = required  
**?** = unsure  
**i** = ideally available  
*(blank)* = not required

| Dependencies  | agent | group | observation | planning | knowledge | ontology | CFAs  |
|:--------------|:-----:|:-----:|:-----------:|:--------:|:---------:|:--------:|:-----:|
| DirectHarvest | **X** |       | **X**       | **X**    |           | **i**    |       |
| Metavents     | **X** |       | **X**       | **X**    | **X**     | **i**    | **X** |
| Humm          |       |       | **X**       | **X**    |           | **i**    | **X** |
| Hylo          | **X** | **?** | **X**       | **i**    |           | **i**    | **i** |
| bHive         | **X** |       | **X**       | **X**    |           | **i**    |       |
| BuildSort     | **X** | **X** | **X**       | **X**    | **?**     | **i**    | **?** |
| RedGrid       | **X** |       | **X**       | **X**    |           |          |       |







### Module stewards

Unless indicated otherwise above, all modules are currently being developed by the HoloREA team. There are some informal offers for assistance from a handful of community members, but regardless we are a small and understaffed team given the task ahead.

Our hope is that other groups will take on the responsibility of engineering some modules and drive their development with 'external' (hoping this term loses all meaning) involvement from *us*, not the other way around. [@pospi](https://github.com/pospi) has put some suggestions in the below table where stewardship seems appropriate to them.

| Stewards   |           |
|:-----------|:----------|
| agent      | HoloREA   |
| group      | Holochain (delegated authority = core feature?) |
| observation | HoloREA  |
| planning   | HoloREA   |
| knowledge  | Metavents |
| ontology   | WebCivics |
| CFAs       | Metavents |










## Next steps & path forward

These last couple of weeks have been a lot of information to process and a lot of conversations to have, and it will take some time to convey all our individual understandings and cohere into action. We will probably need to have some community meetings to connect and strategise (I imagine Commons Engine will coordinate that). It all begs the question- can we augment these coordination activities to make them easier, and also scale them to work in larger group sizes? How do we create a management system for global-scale collaboration?

...yeah, it's obvious I've been talking with [@mediaprophet](https://github.com/mediaprophet) and other semantic web people, because the answer I have is that [there's an ontology for that](http://stratml.us/).

Ideally, this gives us an avenue towards collaborating with not just Holochain but communities outside of it. How can we do an integration between Hylo and [Solid](https://solid.inrupt.com/)? How can we make Holochain semantic web compatible? If we can join those two communities, potentially we can get SemWeb people and Holochain people contributing in each other's spaces&mdash; we can certainly get SemWeb people contributing to ValueFlows, because that's where it originated and all the core members come from a SemWeb background.

Possible steps forward:

1. Finalise the above matrices and company definitions and formalise them as StratML/[foaf](http://xmlns.com/foaf/spec/)/etc records.
2. Implement a Solid server as a Holochain zome (seems simple, just HTTP verbs and RDF storage; you'd have to allow raw HTTP through the zome API though). This would also provide a foundation to enable the simple and speedy creation of various `ontology` DHTs.
3. Connect the Holochain "collaboration database" to the global network of existing Solid PODs, allowing anyone to pick and choose where to store their data (at zero effort).
4. Show other devs how to interact with it and encourage others to contribute.
5. Build interfaces around managing this data and launch some kind of awesome global collaboration platform. [@rushkoff](https://github.com/rushkoff) is always saying, *"find the others"*. Tools like this should be in everyone's contacts database.
6. Extend with other ontologies to enhance functionality; specifically intersections between users, locations, projects & concepts / 'hashtags'. The importance of this kind of "ecosystem mapping" tool keeps repeatedly coming up for me in a variety of contexts lately.

Relevant prior art in this area:

- https://www.topincs.com/SemanticCartography - via [@babonet13](https://github.com/babonet13)

Just some hair-brained suggestions. All comment, improvement & thoughts welcome. Please feel free to update this page directly and to use [this project's issues](https://github.com/holo-rea/ecosystem/issues) to debate topics, ask questions or coordinate with other contributors.

You can also clone this wiki as a git repo for editing via `git@github.com:holo-rea/ecosystem.wiki.git` and subscribe to its feed at `https://github.com/holo-rea/ecosystem/wiki.atom`.
