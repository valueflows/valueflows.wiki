## Use Cases

### Exchanging work and usage for apple juice

Alice *provides* 3 hours of her work and 2 hours of usage on some equipment, in exchange Bob *provides* 20L of apple juice. Applied exchange rates:
* juice 5L / work 1h
* juice 2.5L / usage 1h

See also: [PR#301](https://github.com/valueflows/valueflows/pull/301)

### Hospitality exchange

Bob provides accommodation to other people in his house with 3 rooms. He has a schedule which keeps track of availability for each room. People who consider using those rooms, can see the availability. At the same time the can not see who in particular occupies which room at which time, only Bob can see that.

Out in the wild: https://fairbnb.coop/

## Requirements

### Agent can create any number of Proposals for the same Intent

### Agent can clearly track Commitments satisfying an Intent

Use cases: [UC: Hospitality exchange](https://github.com/valueflows/valueflows/wiki/_new#hospitality-exchange)

### Agent can specify *optimal*, *minimum* and *maximum* quantity in any Intent

### Agent can reference from any Proposal specific Intents in their plan

Agent who has existing plan, expressed through *intents* with specific quantities. Can reference those intents directly from proposals.

Use cases: [UC: Hospitality exchange](https://github.com/valueflows/valueflows/wiki/_new#hospitality-exchange)

See also: [Issue#118](https://github.com/valueflows/valueflows/issues/118)

### Agents can include Reciprocity Ratios in Exchange Agreements

Based on [UC: Exchanging work and usage for apple juice](https://github.com/valueflows/valueflows/wiki/_new#exchanging-work-and-usage-for-apple-juice). Exchange Agreement needs to include ratios between pairs of mutually reciprocal flows.
