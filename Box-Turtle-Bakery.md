# Box Turtle Bakery

https://boxturtlebakery.com/

- [About](#about)
- [Interest area / market vertical](#interest-area--market-vertical)
- [Location](#location)
- [Collaboration structure](#collaboration-structure)
- [Status of engagement](#status-of-engagement)
- [Internal economy](#internal-economy)
    - [Skills utilised](#skills-utilised)
    - [Resources managed](#resources-managed)
- [External economy](#external-economy)
    - [Input resources](#input-resources)
    - [Required skills](#required-skills)
    - [Output resources](#output-resources)
    - [Provided skills](#provided-skills)

## About

I currently have simple website and ordering application for my small-business written in Python and running in Google’s AppEngine on their older version object database. My back-end is approaching end-of-life so I need to build a replacement mid to late 2020. I’m thinking this will be relatively manageable to replicate on Holochain and useful to a lot of small organizations in my same situation. I would hope to leverage work done on REA, currencies, blogging, social media, etc. to allow a simple app like this to expand it’s functionality in the future. 

**Approach:**
My sense is that understanding or even awareness of things like distributed computing and alternative economic models are extremely limited in my community. My region has 3 major research universities, but it is still not as much of a technology or even idea hotbed as other areas. My area is progressive, but generally skeptical about collaboration in many different forms. This is currently a self-funded spare-time effort for me and and so I'm going need to be very tactical about how I get this ball rolling in my community. I think I need to build some small things that meet cost-effectively meet some different people's needs and use that to sell some bigger collaborative projects. I want to share knowledge globally, but still think I need to focus on adding value locally.

**Functions:**
* Business owners
    * Manage a set of products
    * Allow specific products to be made available for sale to customers for possible specific dates are open ended
    * Invoice customers and manage payments
    * Report on orders
    * Manage customer balances
    * Replace general purpose bookkeeping (FUTURE)
    * Analytical tools which help with decision making by combining financials with resources and time (FUTURE)
    * Marketing Integration (FUTURE)
* Customers
    * View information on products and ordering
    * Make/cancel an order
    * View order history
    * Manage a balance - pre or post pay for orders

## Interest area / market vertical

My intent is to make this a tool for general use by small organizations in my community. It might have some vertical features which are more specific to baking and agriculture.

## Location

Town of Carrboro in the Piedmont Region of the state of North Carolina in the USA.

## Collaboration structure

- Group type: Initial work would be done within my 1-person company, but future efforts would engage other organizations in my community (I don't I think I will be more successful if I build a working example first)
- Access type: open access
- Software type: open source

## Status of engagement

- Project stage: under development
- Adopting the ValueFlows protocol: `NEGOTIATING`
- Building on Holo-REA: `NEGOTIATING`
- Collaborating on shared UI frameworks: `UNSTARTED` (I will probably build my front-end with Elm)
- ValueFlows GraphQL API has been integrated: `PLANNING` (I might be naive, but I'm not sold yet on using a separate query layer)

## Internal economy

### Skills utilised

For the 1st phase I'm my own domain expert as a business owner/operator. I also did IT work previously for 20 years in large organizations with work across the full systems lifecycle, in a variety of languages, across the application/database/network space. 

### Resources managed

1. Products made with recipes using resources pulled from inventory
1. Orders made by customers from a set of products offered on a particular day
1. Marketing information that supports the above

## External economy

### Input resources

Plans and deliverables of other REA projects: I want to try to leverage as much as I can without making it more complicated than it needs to be. From more of a business level, there are lots of potentially overlapping projects such as [Shiro](https://forum.holochain.org/t/shiro-coordination-for-local-food-communities/642/3) but there may be lots of complications in the timing and specifics of the use-cases that allow this to work.

### Required skills

All of the Holochain and REA background information and informational assistance. I think we are all learning, but help with the appropriate patterns to us in the implementation is critical. I've done a couple of weeks of Holochain dev-camp, but am new to Rust and have really only dabbled intermittently with web development.

### Output resources

Configurable/extensible application for running the key functions of a small-organization.

### Provided skills

Providing some testing, documentation, and minor fixes to Holochain and/or REA?