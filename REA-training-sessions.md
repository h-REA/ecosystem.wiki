This is an ongoing effort to describe a series of training sessions and tutorials appropriate for instructing software developers on the integration and use of Holo-REA's framework.

<!-- MarkdownTOC -->

- [1. The REA concepts](#1-the-rea-concepts)
- [2. The GraphQL schema](#2-the-graphql-schema)
- [3a. Holo-REA internals](#3a-holo-rea-internals)
- [3b. Integrating REA accounting](#3b-integrating-rea-accounting)
- [Extended sessions: potential use-cases to explore](#extended-sessions-potential-use-cases-to-explore)

<!-- /MarkdownTOC -->


## 1. The REA concepts
    
- Agent
- Resource (unit, qty, spec)
- Event (action, qty, resource or spec)
    - Commitment & Intent
- Process
    - How to create a process


## 2. The GraphQL schema

- benefits of tight API bindings
- schema as implementation & as validator
- integrating with the UI

## 3a. Holo-REA internals

- understanding resolver logic & zome API bindings
- integration testing via GraphQL
- handling cross-DNA record references

## 3b. Integrating REA accounting

- Designing collaboration spaces without coding
- Implementing domain-specific knowledge system extensions
- Restricting `EconomicEvent` functionality
- Designing an REA backend to a traditional website:
    - Identifying which components need to be serviced by which hApps (i.e. profile data can be serviced by Holochain Identity Manager)
    - Create Resource Specification Sheets for the other persistent data.
    - Create the processes the resources will undergo
    - Work out which action/functions will need to be used in order to manipulate the resources to the end goal resource.



## Extended sessions: potential use-cases to explore

- automatic accounting & compliance
- supply chain transparency
- marketplaces, exchanges (specification- just language bindings)
    - algorithmic multilateral exchange rates
- compositional smart contracts
- dependent demand
- sensemaking / ethical ranking
- natural capital accounting, compliance
- project planning / management
    - (large-scale with recipes & multipliers)
- income distribution
- fractally composable collaboration spaces
    - projects as sub-networks
