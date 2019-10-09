[The usual intro to REA](https://en.wikipedia.org/wiki/Resources,_events,_agents_(accounting_model)) focuses on the Exchange pattern, where two Agents trade Resources with each other.

But there is another REA pattern, which [ValueFlows calls Process](https://valueflo.ws/introduction/processes.html) 
and which might be called Conversion or Transformation in other REA references.

Processes create new Resources. They take input Resources and transform them into output Resources. They are often collaborations between different Agents.

For example, here is a Process to create a 3D printed part:

![process pattern](https://user-images.githubusercontent.com/117439/66481117-cfc68080-ea65-11e9-9a0f-d36052e5395c.png)

This was simplified from a real [Sensorica](http://www.sensorica.co/) process. The cartoon follows some of the inputs to the process back to where they came from. For example, the 3D Printer was purchased via donations from 15 community members, as you can see in [the "Where From" information on its Resource page](http://nrp.sensorica.co/accounting/resource/411/).

The general pattern for a Process is simple:
* Resource->InputEvent->Process->OutputEvent->Resource

where each Event has a providing Agent and a receiving Agent.

Usually the receiver of the output Resources is a group Agent that the providing Agents of the inputs are related to. But in those cases, there are implied claims from the providers of the inputs to the receiver of the outputs. In Sensorica, those claims are handled by [Value Equations](https://speakerdeck.com/mikorizal/10-nrp-value-equation-concepts-and-tutorial) that govern how income gets distributed to contributors to the creation of whatever brought the income.

Each Event has an Action, which might be:
* **Use**: the Resource is used by the Process, but after the Process, it is ready for its next Use. The Resource might be affected by the Process, but still exists. The Resource might suffer some wear and tear, or in the case of an agricultural field, might be degraded or even improved in the Process (such as by adding some compost).
* **Consume**: the Resource goes into the Process and is gone from its previous existence.
* **Cite**: the Resource was used by the Process as a design or idea but the Resource itself is not affected, except that it becomes more valuable the more it is cited.
* **Work**: a human deployed some of their labor power, which may have some additional properties such as skill or experience.
* **Produce**: the Resource was created by the Process. The output Resource does not need to be a material object. It can be a service. Or a collective experience, ephemeral but still useful.

In the cartoon,
* the 3D Printer was used
* the polymer was consumed
* the design was cited
    * but the work that created the design required some special skills
* the work of operating the 3D Printer required some training and experience.

Here you can see [screenprints from the real Sensorica Process in context](https://speakerdeck.com/mikorizal/nrp-round-trip).

There are other Process patterns, for example where the same resource goes into and comes out of a Process.  This could happen when something is repaired or created in stages; or when something is transported.  Some additional Event Actions:
* **Accept** and **Modify**
* **Pickup** and **Dropoff**

Here is a [story about pie](http://mikorizal.org/ValueFlows-Story.pdf) (yum!) that gives a longer and more complete example, including doing, planning, and a recipe.  It also includes Exchanges and Processes.
