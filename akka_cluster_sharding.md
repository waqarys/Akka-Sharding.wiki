# Akka Cluster Sharding
- _Sharding (or Partitioning)_ is used by databases to improve resilience and elasticity.
- The Akka Toolkit provides _Cluster Sharding_ as a way to introduce _Sharding_ in your application.
- Instead of distributing database records across a cluster we distribute _Actors_.
- Each Actor acts as a _Consistency_ boundary for the data it manages.

## Terminology 
![Terminology](images/terminology.png)
- Akka Cluster Sharding consists of four main components:
    - Entities
    - Shards
    - Shard Region
    - Shard Coordinator
    
## Entities
![Entities](images/entities.png)
- The basic unit in Akka Cluster Sharding is an _Actor_ called an _Entity_.
- _Entities_ are identified by a unique identifier or _Entity Id_.
- They are unique. There is only one _Entity_ per _Entity Id_ in the cluster.
- Messages are addressed to the _Entity Id_ and processed by the _Entity_.
- This allows the _Entity_ to act as a single source of truth.
- It provides _Strong Consistency_.

## Shards
![Shards](images/shards.png)
- _Entities_ are distributed in _Shards_.
- Each _Shard_ contains a number of _Entities_.
- The exact distribution of _Entities_ depends on a function which produces a _Shard Id_, usually based on the _Entity Id_.

## Shard Regions
![Shard Regions](images/shard_region.png)
- _Shards_ are distributed into _Shard Regions_.
- Each _Shard Region_ contains a number of _Shards_.
- For a type of _Entity_, there is usually one _Shard Region_ per JVM.

## Shard Coordinator
![Shard Coordinator](images/shard_coordinator.png)
- _Shards_ are managed by the _Shard Coordinator_.
- The _Shard Coordinator_ runs as an _Akka Cluster Singleton_.
- It is responsible for ensuring that the system knows where to send messages addressed to a specific _Entity_.
- It provides the location of the associated _Shard_ which can then be used to locate the specific _Entity_.
- Backed by either _Akka Distributed Data_ or _Akka Persistence_.
