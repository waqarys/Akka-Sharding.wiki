# Entity and Shard Ids

## Entity Ids
```scala 
val entityid = context.self.path.name
```
- _Entity Ids_ are used to uniquely identify each _Entity_.
- They are used to create the name of the actor.
- They must be unique across the entire cluster.
- Often, these corresponds to the domain concept that your _Entity_ is modelling.
- I.E. This is often the identifier for your _Aggregate Root_.

## Entity Id Extractors
```scala
case class MyEnvelope(entityId: String, message: Any)

val idExtractor: ExtractEntityId = {
  case MyEnvelope(id,msg) => (id, msg)
}
```
- An _Extractor_ function is used to process each incoming message and separate it into:
    - An _Entity Id_
    - A _Message_ to be passed to the _Entity_ actor.
- A common pattern is to create an _Envelope_ that contains the _Entity Id_ and the _Message_.
- An _Envelope_ is not necessary if you can process the message to extract an _Entity Id_.

## Shard Ids
- _Shard Ids_ are used to identify _Shards_.
- Although _Shard Ids_ are unique, many _Entities_ may share the same _Shard Id_.
- Mapping your _Entities_ to a _Shard Id_ is how you control the distribution of your _Entities_.

## Shard Id Extractors
```scala
val shardIdExtractor: ExtractShardId = {
  case MyEnvelope(id, _) =>
    (Math.abs(id.hashCode % totalShards)).toString
}
```
- An _Extractor_ function is used to process each incoming message and produce a _Shard Id_.
- A common pattern is to take the `hashCode` of the _Entity Id_, use a _Modulo_ of the desired number of shards, and then take the absolute value.
- **Cauton:** Taking the absolute value _before_ doing the _Modulo_ can produce a bug if the `hashCode` happens to be `Int.MinValue`.
- **Best Practice:** Aim for roughly 10 shards per node.

## Balancing your Shards
- When selecting a _Shard Id_ and producing an _Extractor_ it is important to consider how the _Shards_ will be balanced.
- A good sharding strategy will result in a fairly random and even distribution of _Entities_.
- A poor sharding strategy will produce hotspots, which results in an uneven workload.
- Hotspots can occur due to unbalanced distribution, or when busy entities are clustered in the same shard.

## Unbalanced Shard Ids
- Shard Ids that result in hotspots:
    - **Names of People** - Hotspots for common names (e.g. John Smith)
    - **Dates** - New (often more active) Entities will be clustered together.
    - **Auto Incrementing Ids** - Like dates, new data becomes clustered.
- The `hashCode/modulo` method is usually effective. Unless you have a strong reason to choose something else it's probably best to stick with it.

 