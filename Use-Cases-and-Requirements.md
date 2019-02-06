## Use Cases

### Hospitality exchange

Bob provides accommodation to other people in his house with 3 rooms. He has a schedule which keeps track of availability for each room. People who consider using those rooms, can see the availability. At the same time the can not see who in particular occupies which room at which time, only Bob can see that.

Out in the wild: https://fairbnb.coop/

See also: [I#309](https://github.com/valueflows/valueflows/issues/309)

### Work exchange

Alice runs an organic farm and offers people to stay there for periods of time in exchange for work. One of the common exchanges: 20h of work for 1 week of accommodation + two meals a day 

Out in the wild: http://wwoof.net/ | https://www.workaway.info/ | https://www.helpx.net/ | https://www.worldpackers.com/

### Apple cider

Small food processing coop provides various products and services to local community:
* apple cider ready for consumption, both in small bottles and bulk containers
* pressing consumers apples and packaging cider
* usage of pressing equipment
* pressing training

They practice various ways to reach an agreement, providing any of above in exchange for:
* work
* transportation services
* apples
* bottles

Depending on production they also donate different quantities of cider each month to local social impact organizations.


#### Exchanging work and usage for apple cider

Alice *provides* 3 hours of her work and 2 hours of usage on some equipment, in exchange Bob *provides* 20L of apple cider. Applied exchange rates:
* cider 5L / work 1h
* cider 2.5L / usage 1h

#### Member only proposals

They have membership program and publish additional Proposals exclusively for the members. For example:
* 1L of apple cider in exchange for 10 Faircoins (everyone)
* 1L of apple cider in exchange for 8 Faircoins (members only)

See also: [PR#301](https://github.com/valueflows/valueflows/pull/301)

### Horizontal bio-regional coordination

Food growers, processors and distributors in certain region perform survey among local population. Based on that they coordinate their production plans for next year. CSA, Food Coops and Farmer's market all participate, even though they have different way of establishing relationships with consumers. Since part of the food gets imported as well as exported, they also coordinate with other bio-regions. 

### Packaging

Some products use reusable packaging, other ones disposable which requires recycling or composting. Even reusable packaging at some point needs to get recycled or composted. Food growers, processors and distributors keep track on packaging, not only among themselves but also among consumers.
* producers, processors and distributors use wooden crates to transport products in bulk
* some processors use glass bottles and jars which consumers return and sometimes break
* distributors use paper bags which consumers burn and compost themselves
* processors and distributors use stainless steels containers to transport products in bulk, consumers bring their own different kinds of containers to pick up small quantities from distributors. Those stainless steel containers need to get washed and require keeping track of how many stay clean, how many occupied and how many needs to get washed.

### Nomadic bee keeper

Bob specializes in bee keeping and he offers harvesting of other people's hives. He asks for 10% of the harvested honey in exchange for his service.

### Transportation

#### relocation

##### non serial

Alice transports 100kg of her apples between two different places.

##### packaged

Alice packages 100kg of apples in a bag (with tracking number she created), moves it to another place and unpacks it

##### serial

Alice transports a one of cider presses (with serial number) between two different places.

#### pick-up

##### non serial

Bob receives 100kg of apples from Alice and he picks them up himself.

##### packaged

Alice packages 100kg of apples in a bag
1. with tracking number she created
2. with tracking number Bob created

Bob picks up that bag, transports it to his place and unpacks there.

##### serial

Bob picks up one of Alice's cider presses (with serial number) and takes to his place.

#### delivery

##### non serial

Alice provides 100kg of apples to Bob and she delivers them herself.

##### packaged

Alice packages 100kg of apples in a bag
1. with tracking number she created
2. with tracking number Bob created

she transports it to Bob's place and Bob unpacks it there.

##### serial

Alice delivers one of her cider presses (with serial number) to Bob's place.

#### shipping

##### non serial

Bob receives 100kg of apples from Alice and Claudia transports them.

##### packaged

Alice packages 100kg of apples in a bag (with tracking number Claudia created). Claudia transports that bag to Bob's place. Bob unpacks it there.

##### serial

Claudia picks up one of Alice's cider presses (with serial number) and delivers it to Bob's place.

#### shipping / relocation

##### concurrent

Claudia picks up 70kg of apples from Alice and 40kg of apples from Bob, then she drops off in two different places that 70kg of apples for Alice and that 40kg of apples for Bob.

#### passenger

##### rideshare

Alice picks up Bob in one place and drops off in another.

### Independent, shared therapy studios

10 people use 3 different therapy studios, 3 of those people: Alice, Bob and Claudia each stay in control of one of those studios. Usage scenarios include
* Alice uses studio she controls whenever she needs.
* Often Alice agrees that Daniel, Erica (or one of 7 other people) can use the studio she controls on specific times.
* Sometimes Alice has to agree with Bob or Claudia that she will use one of the studios they control on specific time. For example when she already agreed that someone else will use studio that she controls at that specific time.

Out in the wild: https://www.studiotime.io/

### Mixed currency exchanges

People using LETS (mutual credit) called Ollines in [Tepoztlán](https://en.wikipedia.org/wiki/Tepoztl%C3%A1n) sometimes offer product in exchange for some MXN and some Ollines. For example

* 500g of 100% chocolate for 80 MXN + 20 Ollines
* 1kg of coffee for 100 MXN + 30 Ollines

See also: [I#384](https://github.com/valueflows/valueflows/pull/384#issuecomment-451689609)

### Pick-up truck distributing farmers product

Small pick-up truck loads boxes of products from different farmers. Then it drives around and distributes them to consumers. Consumers haven't per-ordered food and the driver makes agreements with them on spot based on Proposals each of the farmers provided. Driver offers distribution to farmers as service under independent agreement with each farmer, ownership of products goes directly from producer to consumer.

Related UC: [Nomadic bee keeper](https://github.com/valueflows/valueflows/wiki/Use-Cases-and-Requirements#nomadic-bee-keeper)

### Shared tools

Local community maintains a shed where they keep shared tools. They maintain each category of tools as one resource with certain number of items in it. People can use those tools, for example:
* Use 5 electric drills (out of 23 in total) for 3 hours

### Citations and value flows

In an open value network, where income is paid according to contribution, often the value flow is traversed, and all the contributions calculated according to agreed upon formulas for splitting up income.  For that to happen, all events need to record the observed data needed for those calculations.  For a citation, someone producing a material resource would cite the design of that material resource.

But there needs to be a way to value that citation.  In this case, the agent citing a resource records the percentage of use value they think that resource provided for the process being worked on.  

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

Exchange Agreement needs to include ratios between pairs of mutually reciprocal flows.

Use cases: [UC: Exchanging work and usage for apple juice](https://github.com/valueflows/valueflows/wiki/Use-Cases-and-Requirements#exchanging-work-and-usage-for-apple-juice)

### Agents can specify audience for any Proposal

Any proposal can specify intended audience. Sometimes that audience only can see that proposal, usually only agents in that audience can respond to it.

Use cases: [UC: Hospitality exchange](https://github.com/valueflows/valueflows/wiki/Use-Cases-and-Requirements#food-coop)

See also: [I#374](https://github.com/valueflows/valueflows/issues/374)