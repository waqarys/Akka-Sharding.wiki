# Minimum Number of Members

## Load During Startup
![Load During Startup](images/load_during_startup.png)
- When a system is starting up, you may have only one member. Other will add up later.
- If the system experiences load during startup it can cause the first member to receive all the _Shards_.
- This may cause the member to become unresponsive as it handles all of the load.

## Remembering Entities
![Remembering Entities](images/remembering_entities.png)
- When _Remembering Entities_ are enabled this problem is more severe.
- In addition to _Entities_ started on demand, it will start any remembered _Entities_.
- This could mean several thousand _Entities_ being created during startup.
- All of these _Entities_ will live on the same single cluster member.

## Rebalancing During Startup
![Rebalancing During Startup](images/rebalancing_during_startup.png)
- Even if your system survives the initial startup, it will then be forced to rebalance as the remaining nodes are added.
- This rebalance will hurt performance, and could potentially take a long time.

## Minimum Number of Members
```groovy
akka.cluster.min-nr-of-members = 3
```
- To prevent unnecessary rebalances during cluster startup we can use the `min-nr-of-members` configuration value.
- Members remain in a _joining_ state until the minimum requirement is met.
- _Joining_ members cannot host _Shards_.
- _Shards_ won't be allocated until the cluster has the required members.
- This can prevent the node from becoming overwhelmed, and eliminate unnecessary rebalancing.
