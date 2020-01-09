We are exploring a collaboration with CoMakery to start learning through "eating our own dogfood".  CoMakery is being discussed as an app that can be used to log contributions to Holochain and pay for those contributions.

As an initial exploration, here is a rough mapping of CoMakery and Holo-REA. (Once we get too much information here, this can be broken off into a separate page.)

| CoMakery | Holo-REA | Comments |
| -------- | ------- | -------- |
| Mission | ? | This is a vision that people can opt into further by creating a project |
| Project |  Agent? | a group agent. Projects represent work to be done. The work in the project is defined by a project owner. Project owner's can be an abstract group like a DAO or Company that can specify work to be done and compensation denominated in tokens. |
| Project.mission | ? | projects belong to missions. They can also be one off projects that are not associated with a larger mission  |
| Project.token | ? | a resource classification, not sure how to best relate it to the project. This is the incentive for completing tasks. Could be a unit used in a value equation. CoMakery has models where tokens are equal to revenue share / royalty or company stock. If a future payout will be calculated the token can be the contribution unity that is the input for the value equation. Token does not necessarily have to be transferable and could be reputational, etc. |
| Project.description | Agent.note |  |
| Project.video | ? | possibly a resource related to the project. The video is to describe the project to people working on the project. Also, the video helps the project convince investors of time or money of the value of the project to them. |
| Project.budget | Intent.quantity? | not completely spec'd out in Holo-REA. This is uppper limit of tokens / units / stock that will be distributed to contributors for this project. This matters not just if there are fixed tokens - it also matters for dynamic equity, to avoid having your past contribution overly diluted by contributors in the future. |
| Project.visibility | ? | don't have |
| Project.url | Agent.uri |  |
| Project.awardsVisibility | ? | don't have |
| Project.legalOwner | AgentRelationship.object.name | an AgentRelationship with role of legalOwner |
| Project.images | ? | don't have except a logo - maybe should be resources of the project |
| Project.chatChannel | ? | connects to Discord, Slack could also be connected to Hylo or Holo chats |
| Project.members | AgentRelationship.object.name | people on the site add their blockchain addresses to their account and could add credentials for Holo |
| Batch | Process? | Batches are a group of tasks that can be completed at one time. Is there a relationship to recipes? CoMakery has clone-able / repeatable tasks and will likely have clone-able repeatable batches / tasks. |
| Batch.name | Process.name |  |
| Batch.goal | ? | This is a way of describing to participants of the batch why they are working on this. Borrowed from experience in agile project management where engineers become more effective by understanding the business purpose for completing the work so they can make intelligent tradeoffs. |
| Batch.description | Process.note |  |
| Batch.image | ? | High level diagram for people to grock the whole structure / purpose of the batch.  |
| Task | Intent |  |
| Task.name | Intent.name |  |
| Task.type | Intent.resourceClassifiedAs? | need to look at the list |
| Task.expectedBenefits | ? |  |
| Task.acceptanceRequirements | ? |  |
| Task.image | ? |  |
| Task.description | Intent.note |  |
| Task.minExperienceRequired | ? | could possibly bundle this into type or work. Yes, definitely related to type of work. Users have skill rating based on the tasks of a specific type they have completed in the past. |
| Task.awardAmount | Intent.flowQuantity | but this is a different Intent, related through a Proposal. Award amount is denominated in tokens... but indicating flow is the big and interesting change here :) |
| Task.howManyTimes | ? |  this is how many times the task can be repeated |
| Task.workManyTimes | ? |  |
| Task.whereSubmitWork | ? |  project owners review the work. Probably related to REA Claims. |
| Task.status | ? | ready, started, submitted, approved, paid, rejected - mostly can be derived |
| Submission | EconomicEvent | |
| Submission.url | ? |  |
| Submission.comment | EconomicEvent.note |  |
| Submission.image | EconomicEvent.image |  |
| Review | ? | when work is submitted it hangs out until the project owner approves it. Project owner can be a person, company, DAO, or other entity with approval decision making authority. |
| Review.comment | ? |  |
| Review.acceptReject | ? |  |
| Review.payContributor | EconomicEvent that pays? |  |

Questions:
1. How does submission of a deliverable trigger the review?

When the contributor submits the work, it shows up in the project owner's To Review column. The My Tasks view is subjective from the perspective of the roles and skills you have. For instance you only see Ready tasks you are qualified for and you only see the To Review tasks for projects that you are a project owner / admin for.



