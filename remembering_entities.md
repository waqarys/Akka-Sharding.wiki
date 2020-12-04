# Remembering Entities

## Rebalancing Entities
![Rebalancing Entities](images/rebalancing_entities.png)
- When a _rebalance_ occurs, _Entities_ will be migrated to another node.
- Those _Entities_ are not automatically restarted.
- Instead, they will be restarted on demand if they receive a message.
- What if we want the _Entity_ to automatically restart ?

## Remember Entities
```scala
ClusterShardingSettings(system).withRememberEntities(true)
akka.cluster.sharding.remember-entities = on
```
- _Remember Entities_ can be enabled on the `ClusterShardingSettings` or through configuration.
- It allows the cluster to keep track of which entities are running.
- If a node is _restarted_, then it will restore those entities.
- Similarly, if a node is _rebalanced_ then the entities will be restarted in their new location.
- _Remember Entities_ works by informing every member of the cluster each time an _Entity_ is started or stopped.
- This is done using _Akka Distributed Data_
- The list of _Entities_ is stored using _Durable Storage_
    - It can be recovered even after a full cluster restart.
    
## Starting the Entity
```scala
val shardIdEExtractor: ExtractShardId = {
  case Envelope(entityId, _) =>
    Math.abs(entityId.hashCode % 30).toString
  case ShardRegion.StartEntity(entityId) =>
    Math.abs(entityId.hashCode % 30).toString
}
```
- In order to start the entity, the `ExtractShardId` function neds to handle `StartEntiry`.
- This allows it to determine which shard the entity will be on, based on the Id of the Entity.
- This implies that the _Shard Id_ can be extracted from just the _Entity Id_.

## Remember Entities and Passivation
```scala
context.parent ! Passivate(PoisonPill)
```
- **Note:** _Remember Entities_ will disable automatic _Passivation_.
- **Recall:** To _passivate_ an _Entity_ manually the _Entity_ can send a `Passivate` message to it's parent.

## Cost of Remembering Entities
- _Remembering Entities_ is not cheap.
- It requires all nodes in the cluster to be aware of all running entitis.
- This introduces overhead when starting/stopping entities.
- **Best Practice:** Limit _Remember Entities_ to cases where you have a small number of active entities.

## When to Remember Entities
- _Remember Entities_ is not needed in most cases.
- _Entities_ will automatically start up when they are needed, and _passivate_ when they are not.
- Use cases for _Remember Entities_ include:
    - When the _Entity_ has a scheduled process that may not have completed.
    - When the time to restart an _Entity_ on demand could cause the system to backup.
    - When the resource savings of passivating the _Entities_ are insignificant.
    
