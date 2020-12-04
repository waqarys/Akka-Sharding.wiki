# Passivation

## Memory Limitations
![Memory Limitations](images/memory_limitations.png)
- Sharding provides a way to serve reads directly from memory, rather than the databases.
- However, keeping all actors in memory all the time is unreasonable for most applications.
- Akka Cluster Sharding provides _Passivation_ as a way to remove idle actors from memory.

## Passivation
![Passivation](images/passivation.png)
- _Passivation_ operates on a configurable time period.
- Each actor tracks the last time it processed a message.
- If it hasn't processed a message in the configured time period, then it will _Passivate_.
- This removes the actor from memory.

## Passivation and Recovery
![Passivation and Recovery](images/passivation_and_recovery.png)
- When the actor is removed from memory, all of it's state will be lost.
- If necessary, state will need to be recovered next time the actor starts up.
- This often means setting up the actor to load state from the database on startup.

## Configuring Passivation
```groovy
akka.cluster.sharding.passivate-idle-entity-after = 120 seconds
```
- The `passivate-idle-entity-after` setting allows you to customize when entities will passivate.
- Ideally, you want actors to remain _in-memory_ as long as they are active.
- This allows you to maximize the benefit of the _in-memory_ state.

## Manual Passivation
```scala
import ShardRegion.Passivate
context.parent ! Passivate(stopMessage = Stop)
```
- Sometimes it is necessary to manually passivate an actor.
- Sending the parent actor a `Passivate` message will trigger the passivation process.
- The parent _Shard_ will begin buffering new messages to the actor.
- It will then send the `stopMessage` to the actor to trigger it's termination.
- Once the actor has been terminated, buffered messages can be delivered to a new incarnation.

## Early/Late Passivation
![Early/Late Passivation](images/early_late_passivation.png)
- Tuning the passivation time can have a big impact on your application.
- Early passivation can result in more frequent database access.
    - This can reduce or eliminate the benefit of stateful actors.
- Late passivation can result in high memory usage.
    - This can make your application fragile or expensive to operate.
- **Best Practice:** Determine the time the actor is active and set that as your passivation time.
- **Best Practice:** Watch your memory usage. If it is too high, shorten your passivation time.