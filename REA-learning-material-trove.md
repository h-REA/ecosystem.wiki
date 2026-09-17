# REA learning material trove

An (incomplete) consolidation of works relevant to REA accounting, ValueFlows and the various implementations thereof.

> **Link maintenance, 2026-09-16.** Every external link on this page was checked. Where a page had moved, it now points at its new home; where it was gone, it points at an Internet Archive snapshot, which is why some links read `web.archive.org`. Two sources were gone and unarchived, and are named in the text without a link. If you find a link that has rotted since, please fix it or [open an issue](https://github.com/h-REA/hREA/issues).

<!-- MarkdownTOC -->

- [The 10,000ft Overview](#the-10000ft-overview)
- [History](#history)
- [REA: The Theory](#rea-the-theory)
- [ValueFlows: The Protocol](#valueflows-the-protocol)
	- [ValueFlows code](#valueflows-code)
- [Open Source Implementations](#open-source-implementations)
- [ValueFlows-compatible apps](#valueflows-compatible-apps)
- [Applying the model](#applying-the-model)
	- [Open Value Networks](#open-value-networks)
	- [Value Equations](#value-equations)
	- [Dependant demand](#dependant-demand)
	- [Others](#others)
- [Case studies](#case-studies)
	- [Circular economy](#circular-economy)
- [Visions of the future](#visions-of-the-future)
	- [Specific topics](#specific-topics)
	- [System designs & technical explorations](#system-designs--technical-explorations)
	- [Warnings & words of caution](#warnings--words-of-caution)
- [Documentation and guides](#documentation-and-guides)
	- [Documentation for particular REA-based systems](#documentation-for-particular-rea-based-systems)
	- [Implementation guidelines for developers and communities](#implementation-guidelines-for-developers-and-communities)
- [Example data](#example-data)
- [Related works](#related-works)
- [Communities to connect with](#communities-to-connect-with)

<!-- /MarkdownTOC -->




## The 10,000ft Overview

- The [official ValueFlows site](https://valueflo.ws) details the protocol & conceptual overview as well as some examples and use-cases.
- [What is REA?](http://reatechnology.com/what-is-rea.html) on the REA Technology website provides a good overview from a business perspective, though some terminology is outdated.
- The [P2P Foundation wiki page on REA](https://wiki.p2pfoundation.net/Resource-Event-Agent_Model)
- [Understanding the ValueFlows model](https://www.lowimpact.org/posts/value-flows-model-lynn-foster-mikorizal-part-1) and [How the ValueFlows model can change the world](https://www.lowimpact.org/posts/value-flows-model-lynn-foster-mikorizal-part-2) (2-part series)
- A recorded [ValueFlows information session](https://soundcloud.com/pos-pi/valueflows-info-session-scuttlecamp2019) from the inaugral [Scuttlebutt](https://www.scuttlebutt.nz/) camp (audio, 42min)





## History

- [Chronology of events](https://github.com/django-rea/rea-app/wiki#background-info) in `rea-app` wiki (most material also linked on this page)
- [Mikorizal's 3.5 paths to the future](http://mikorizal.org/futures.html)
- [Accounting Is Big Data: How Research Becomes Reality](https://aaahq.org/Meetings/2016/Accounting-Is-Big-Data-Conference/Video-Gallery/AIBD-Video-10-Public) - REA Accounting as described by its original designer, William E. McCarthy (video, 31min)





## REA: The Theory

- Bill McCarthy's [seminal paper that defines REA](https://msu.edu/user/mccarth4/McCarthy.pdf)
    - [Addendum from Bob Haugen](https://github.com/valueflows/valueflows/wiki/REA-Processes) clarifying additions to the model not covered in the original paper
- McCarthy's other [early papers on the REA theoretical model](https://msu.edu/~mccarth4/)
- Bob Haugen & Bill McCarthy evolve [the application of REA to internet supply chains](http://www.jeffsutherland.org/oopsla2000/mccarthy/mccarthy.htm)
- [Expanding REA to cover ad-hoc networks](http://mikorizal.org/BeyondTheEnterprise.html) of external economic entities
- [REA as a foundation for business modelling](https://www.researchgate.net/profile/Wim_Laurier/publication/229058875_The_Resource-Event-Agent_Ontology_as_a_foundation_for_business_modeling/links/09e414ffd5784bb751000000/The-Resource-Event-Agent-Ontology-as-a-foundation-for-business-modeling.pdf)






## ValueFlows: The Protocol

- [App functional specifications](https://github.com/valueflows/vf-apps)
- [Flow traversal algorithm](https://github.com/valueflows/vf-apps-traversing-the-flows)
- [Recipes for repeated process flows](https://github.com/valueflows/vf-apps-recipes)
- Use of ValueFlows in [planning within federated economic networks](https://github.com/valueflows/vf-apps-planning/)
- [Requirements for agent functionality](https://github.com/valueflows/vf-apps-agents) in VF-compatible apps
- [ValueFlows project wiki](https://github.com/valueflows/valueflows/wiki)
- [April 2019 deep dive on ValueFlows protocol](https://www.youtube.com/watch?v=N4M0hmq3GEc) (video, 2hrs)

### ValueFlows code

- [ValueFlows RDF grammar](https://github.com/valueflows/valueflows)
- [ValueFlows GraphQL reference spec](https://github.com/valueflows/vf-graphql) (includes visual schema browser)






## Open Source Implementations

These are public domain systems which implement the ValueFlows protocol.

- [Django (Sensorica NRP)](https://github.com/django-rea/nrp)
    - See also these forks: [OCP](https://github.com/django-rea/rea-app/), [FreedomCoop](https://github.com/freedomcoop/valuenetwork/), [LearnDeep](https://github.com/LearnDeepMilwaukee/valuenetwork)
- [Holochain (hREA)](https://github.com/h-rea/hrea)
    - [Module breakdown](https://github.com/h-rea/ecosystem/wiki/Modules-in-the-hREA-framework)
    - [Prototype demo](https://www.youtube.com/watch?v=4MujZoqZx70&feature=youtu.be) (video)
- [Scuttlebutt (`economic-sentences-graphql`)](https://github.com/open-app/economic-sentences-graphql)
- [Solid (SolidBase)](https://web.archive.org/web/20210120093104/https://app.solidbase.info/)





## ValueFlows-compatible apps

- List in the [vf-apps readme](https://github.com/valueflows/vf-apps)
- https://www.workday.com/
- https://web.archive.org/web/20220108125920/http://www.fifthseasoncoop.com/
- [Quick Response Engine](https://en.wikipedia.org/wiki/Quick_Response_Engine), the original prototype built by [@bhaugen](https://github.com/bhaugen) at Bosch. Featured realtime material requirements planning and immediate interactive trouble-shooting of problems.

https://openfoodnetwork.org/ also deserves an honourable mention, as it is an REA-like system.





## Applying the model

These are things that REA accounting can be applied in order to achieve. In most cases there are real case studies to support these theories; others are as yet untested.

### Open Value Networks

Open networks of contributors co-creating value, pioneered by Sensorica.

- Fantastic [definition of OVNs](https://web.archive.org/web/20220529084808/http://valuenetwork.referata.com/wiki/Main_Page) on the ValueNetwork wiki
- [Open Value Networks: A Third Coasian Alternative to Firms and Markets](https://drive.google.com/file/d/0BxlqOeaPnXHfTkpPRlFNbzcxR0k/view) (slides)

### Value Equations

One possible model for determining exchange rates and value equivalence in REA systems, designed by [@fosterlynn](https://github.com/fosterlynn) for Sensorica NRP.

- [NRP value equation concepts and tutorial](https://speakerdeck.com/mikorizal/10-nrp-value-equation-concepts-and-tutorial)
- [NRP round trip](https://speakerdeck.com/mikorizal/nrp-round-trip) for value creation and reward
- Deep dive into the [value equation algorithm](https://docs.google.com/document/d/1hg0q7zNyuM1OM-8OOoZrkCPpB_EUH8YGLLnfoDFopy4/edit)

### Dependant demand

A technique for balancing supply & demand to avoid overproduction.

- [How the signals used by capitalist supply chains could serve a mutual coordination economy](https://blog.p2pfoundation.net/how-the-signals-used-by-capitalist-supply-chains-could-serve-a-mutual-coordination-economy/) (article)
- [Dependent Demand - a Business Pattern for Balancing Supply and Demand](https://hillside.net/plop/plop97/Proceedings/haugen.pdf) (paper)

### Others

- [Automatic always up-to-date accounting](https://www.valueflo.ws/concepts/accounting/)
- [Ethics equations](https://www.youtube.com/watch?v=O69MWPHYBL8) (video, 45min)




## Case studies

- [Local economic development](https://web.archive.org/web/20210616145422/http://locecon.org/) case studies
    - [more on Mikorizal site](http://mikorizal.org/groups.html)
- [Sensorica](http://www.sensorica.co/): the world's first *Open Value Network*
    - [on what it means](https://www.youtube.com/watch?v=Ixgp8_B9g5A) (video, 18min)
    - [on how it works](https://www.youtube.com/watch?v=CKrScVH0NlY) (video, 19min)

### Circular economy

- Sensorica [proposal to develop a recycling economy](https://docs.google.com/document/d/1g-7Xopde463xW0dGSDwZudhWlUFLzBhnJLzxOBxDEqE/edit) in Montreal
- Various initiatives of the [Reflow Project](https://reflowproject.eu/)





## Visions of the future

- [P2P Accounting for Planetary Survival](https://web.archive.org/web/20220118035212/http://commonstransition.org/p2p-accounting-for-planetary-survival/) (report)
- [Value in the Commons Economy: Developments in Open and Contributory Value Accounting](https://www.boell.de/en/2017/02/01/value-commons-economy-developments-open-and-contributory-value-accounting) (report)
- [Accounting for a New Economy](https://sites.google.com/site/economicgroups/neweconomy) (article)
- [Accounting for good: Ending money and creating resilient communities](https://docs.google.com/presentation/d/1qpjqBv4dU4J7FxWTacFKfu-XqnsOx5GRYF58z9VKSMs/edit) (slides & notes)


### Specific topics

- [The uneasy transition from supply chains to ecosystems: the value creation / value capture dilemma](https://www.academia.edu/10252910/The_uneasy_transition_from_supply_chains_to_ecosystems_The_value-creation_value-capture_dilemma) (paper)


### System designs & technical explorations

- [A minimal bottom-up P2P economic system](https://docs.google.com/document/d/1fNcmyzol72FctBbF3Nh8gLoRj6UbL9CnqLM2F7iuF2o/edit#heading=h.3scqy3a7w6uv) (document)
- ValueFlows as an economic sentence structure (Ivan Minutillo's post is gone and was never archived), and [possible UI/UX](https://cryptpad.fr/pad/#/2/pad/view/64P7o1b-7n8WCppvlhlHoC6xqs6TYqgfuQsE7rrMxn8/) to fit
- Sensorica's [OVN 3.0](https://docs.google.com/document/d/1QX2TK_UaQhSQubp01fByk6_Ruxae7pY8rJ_pWt2xut4/edit) proposal and [technical designs](https://docs.google.com/document/d/1tQXSUid9dvjz8IJ6sM-l77sinR3CPaR6y027lVrlEio/edit)


### Warnings & words of caution

- [ValueFlows, Responsible Technology & Indigenous Wisdom](https://docs.google.com/presentation/d/1qPlu9Z-UJYtoCjpTbCFMyhm74vNPRNlYsWgOmDqhbJY/edit)
- [Open Value Networks: a Panopticon for Makers](https://web.archive.org/web/20211026160508/https://larszimmermann.de/open-value-networks-a-panopticon-for-makers/)



## Documentation and guides

### Documentation for particular REA-based systems

- Sensorica [NRP training slides](https://speakerdeck.com/mikorizal):
    - start with [the overview](https://speakerdeck.com/mikorizal/1-nrp-overview)
    - and then [the one about configuration](https://speakerdeck.com/mikorizal/configuring-nrp)
    - and then follow your nose from there.
- Sensorica [NRP wiki](https://github.com/valnet/valuenetwork/wiki)

### Implementation guidelines for developers and communities

- [Efforts to create ValueFlows app specifications](https://github.com/valueflows/vf-apps)- for example see [#3](https://github.com/valueflows/vf-apps/issues/3) & [#4](https://github.com/valueflows/vf-apps/issues/4)
- [Holochain REA community of practise](https://github.com/h-rea/ecosystem/wiki/Coordinating-the-REA-community-of-practise)






## Example data

Some REA-based systems feature publicly available datasets which can be used on other platforms, especially at the *Recipe* and *Knowledge* layers.

- Sensorica:
    - [Types of resources](https://web.archive.org/web/20211019213638/http://nrp.sensorica.co/accounting/resources/) traded in Sensorica's contributory economy
    - A [recipe for building a wind turbine](https://web.archive.org/web/20210126082951/http://nrp.webfactional.com/accounting/xbomfg/16/)
        - A [plan generated from that recipe](https://web.archive.org/web/20190822202020/http://nrp.webfactional.com/accounting/order-schedule/7/)
    - A budgeting process (this page is gone and was never archived)
    - *...and many more!*




## Related works

These projects have no official affiliation with REA accounting or the ValueFlows protocol, but have been explored in the context of REA and could provide mutually beneficial features.

- [Conversations for Action](https://www.valueflo.ws/concepts/cfa/)- a structured grammar for forming agreements ([possible revisions](https://github.com/valueflows/forum.valueflo.ws/issues/131))
- Compositional smart contracts: creating composable legal frameworks
    - [General overview](https://www.microsoft.com/en-us/research/publication/composing-contracts-an-adventure-in-financial-engineering/) from Microsoft (paper)
    - [Compositional contract specification for REA](https://www.academia.edu/2667600/Compositional_contract_specification_for_REA) (paper)
    - [Structured REA contracts](https://web.archive.org/web/20190917132351/http://www.itu.dk/people/kasper/REA2004/pospapers/KasperOsterbye.pdf) (paper)
- The [MetaIntegral](https://www.metaintegral.com/) impact assessment framework are actively exploring ways to derive their qualitative metrics from quantitative REA data
- [Rapid Sensemaking Framework](https://github.com/rapid-sensemaking-framework/noflo-rsf#non-technical-overview) has a lot of commonalities and some overlap with ValueFlows, particularly `Process`es and `Recipe`s.
- [Modular Organizing Terminology](https://github.com/gcassel/Modular-Organizing-Terminology) intends to facilitate useful communication, coordination and collaboration in diverse social contexts without requiring potentially noisy complexity or specificity.
- [Kinpesa: a system for building reciprocity games](https://github.com/utunga/thankful/blob/master/doc/theory.md) outlines a framework for an abundance economy based on gifting, which focuses on de-leveraging debt and could be built on top of REA data
- A [great list of value accounting initiatives](https://web.archive.org/web/20240507045836/https://docs.google.com/document/d/1UK9eWFjQRbGtF7wAMBNyntT7kZNpvSIe5cSY_VAuE0Q/edit)
- Another [list of economic experiments](http://mikorizal.org/links.html) on the Mikorizal site


## Communities to connect with

- Official [ValueFlows chat group](https://gitter.im/valueflows/welcome)
- [Open App Ecosystem](https://www.loomio.org/g/exAKrBUp/open-app-ecosystem) Loomio group (broader discussion of projects involved with the creation of independent economic networks)
- The `#valueflows` channel on [Scuttlebutt](https://www.scuttlebutt.nz/)
- The [hREA project section](https://web.archive.org/web/20191215160546/https://forum.holochain.org/c/projects/holorea) on the Holochain forum

---

*Last reviewed: 2026-09-16.*
