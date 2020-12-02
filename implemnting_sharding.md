# Implementing Sharding

## Start Sharding
```scala
val shards: ActorRef = ClusterSharding(actorSystem).start(
  "myShardedActors",
  MyShardedActor.props(),
  ClusterShardingSettings(actorSystem),
  idExtractor,
  shardIdExtractor
)
```
- To shard a specific type of actor we use `ClusterSharding.start`.
- `ClusterSharding.start` is called on each node hosting _Shards_.
- This creates a _Shard Region_ on that node.
- We provide:
    - A name for the type of actors being sharded.
    - The `Props` for the actors being sharded.
    - `ClusterShardingSettings`
    - An _Entity Id Extractor_.
    - A _Shard Id Extractor_.
- Produces an _ActorRef_ for the local _Shard Region_.

## Sending a Message
```scala
shards ! MyEnvelope(entityId, someMessage)
```
- Messages are sent to _Entities_ via the local _Shard Region_.
- You can send it messages just like you would any other actor.
- When it receives a message it will use the _Entity Id Extractor_ and _Shard Id Extractor_ to determine the destination _Shard_ and _Entity_.

## Shard Region Lookup
```scala
val shards = ClusterSharding(actorSystem).shardRegion("myShardedActors")
``` 
- You can lookup an existing _Shard Region_ using `ClusterSharding.shardRegion`.
- This allows you to reference an existing _Shard Region_ without recreating it.

## Proxy Mode
```scala
val proxy: ActorRef = ClusterSharding(actorSystem).startProxy(
  "myShardedActors",
  None, //Role
  idExtractor,
  shardIdExtractor
)
```
- If the local node is not hosting _Shards_ (and has no local _Shard Region_), we can create a _Proxy_ instead.
- Use `ClusterSharding.startProxy` to create the proxy.
- The proxy will not create a _Shard Region_ and therefore will not host any _Entities_.
- It can still be used to send messages to the _Entities_ in the same manner as a _Shard Region_.
