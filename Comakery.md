We are exploring a collaboration with CoMakery to start learning through "eating our own dogfood".  CoMakery is being discussed as an app that can be used to log contributions to Holochain and pay for those contributions.

As an initial exploration, here is a rough mapping of CoMakery and HoloREA. (Once we get too much information here, this can be broken off into a separate page.)

| CoMakery | HoloREA | Comments |
| -------- | ------- | -------- |
| Mission | ? | need to understand the essence of this better |
| Project |  Agent? | a group agent |
| Project.mission | ? |  |
| Project.token | ? | a resource classification, not sure how to best relate it to the project |
| Project.description | Agent.note |  |
| Project.video | ? | possibly a resource related to the project |
| Project.budget | Intent.quantity? | not completely spec'd out in HoloREA |
| Project.visibility | ? | don't have |
| Project.url | Agent.uri |  |
| Project.awardsVisibility | ? | don't have |
| Project.legalOwner | AgentRelationship.object.name | an AgentRelationship with role of legalOwner |
| Project.images | ? | don't have except a logo - maybe should be resources of the project |
| Project.chatChannel | ? | ?? |
| Project.members | AgentRelationship.object.name | not sure how to relate people in a chat channel to holochain agents |
| Batch | Process? | possibly... |
| Batch.name | Process.name |  |
| Batch.goal | ? |  |
| Batch.description | Process.note |  |
| Batch.image | ? |  |
| Task | Intent |  |
| Task.name | Intent.name |  |
| Task.type | Intent.resourceClassifiedAs? | need to look at the list |
| Task.expectedBenefits | ? |  |
| Task.acceptanceRequirements | ? |  |
| Task.image | ? |  |
| Task.description | Intent.note |  |
| Task.minExperienceRequired | ? | could possibly bundle this into type or work |
| Task.awardAmount | Intent.flowQuantity | but this is a different Intent, related through a Proposal |
| Task.howManyTimes | ? |  |
| Task.workManyTimes | ? |  |
| Task.whereSubmitWork | ? |  |
| Task.status | ? | ready, started, submitted, approved, paid, rejected - mostly can be derived |
| Review | ? | ?? |
| Review.comment | ? |  |
| Review.acceptReject | ? |  |
| Review.payContributor | EconomicEvent that pays? |  |

I'm missing where the task gets assigned and the work gets done and submitted....

