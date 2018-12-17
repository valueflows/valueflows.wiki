## Use Cases

### Exchanging work and usage for apple juice

Alice *provides* 3 hours of her work and 2 hours of usage on some equipment, in exchange Bob *provides* 20L of apple juice. Applied exchange rates:
* juice 5L / work 1h
* juice 2.5L / usage 1h

See also: [PR#301](https://github.com/valueflows/valueflows/pull/301)

### Hospitality exchange

Bob provides accommodation to other people in his house with 3 rooms. He has a schedule which keeps track of availability for each room. People who consider using those rooms, can see the availability. At the same time the can not see who in particular occupies which room at which time, only Bob can see that.

Out in the wild: https://fairbnb.coop/

# Work exchange

Alice runs an organic farm and offers people to stay there for periods of time in exchange for work. One of the common exchanges: 20h of work for 1 week of accommodation + two meals a day 

Out in the wild: http://wwoof.net/ | https://www.workaway.info/ | https://www.helpx.net/ | https://www.worldpackers.com/


## Requirements

### Agent can create any number of Proposals for the same Intent

Having existing Intents that represent current plan of an agent, for each of those intents they can create any number of Proposals. Whenever agent stays open to enter in exchange agreements, they can even create proposal for each combination of pairs where one intent references them as *provider* and other as *recipient*.

Related requirements: [R: Agent can reference from any Proposal specific Intents in their plan](https://github.com/valueflows/valueflows/wiki/Use-Cases-and-Requirements#agent-can-reference-from-any-proposal-specific-intents-in-their-plan)

Use cases: [UC: Exchanging work and usage for apple juice](https://github.com/valueflows/valueflows/wiki/Use-Cases-and-Requirements#exchanging-work-and-usage-for-apple-juice)

### Agent can clearly track Commitments satisfying an Intent

Use cases: [UC: Hospitality exchange](https://github.com/valueflows/valueflows/wiki/Use-Cases-and-Requirements#hospitality-exchange)

### Agent can specify *optimal*, *minimum* and *maximum* quantity in any Intent

### Agent can reference from any Proposal specific Intents in their plan

Agent who has existing plan, expressed through *intents* with specific quantities. Can reference those intents directly from proposals.

Use cases: [UC: Hospitality exchange](https://github.com/valueflows/valueflows/wiki/Use-Cases-and-Requirements#hospitality-exchange)

See also: [Issue#118](https://github.com/valueflows/valueflows/issues/118)

### Agents can include Reciprocity Ratios in Exchange Agreements

Based on [UC: Exchanging work and usage for apple juice](https://github.com/valueflows/valueflows/wiki/Use-Cases-and-Requirements#exchanging-work-and-usage-for-apple-juice). Exchange Agreement needs to include ratios between pairs of mutually reciprocal flows.
