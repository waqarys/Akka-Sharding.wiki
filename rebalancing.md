# Rebalancing

## Failures
![Failures](images/failures.png)
- **Recall**:
    - Each _Entity_ exists in one _Shard_.
    - Each _Shard_ exists in one _Shard Region_.
    - Each _Shard Region_ exists on one node.
- What happens if a node fails ?
- All of the _Entities_ on that node will become unavailable.

## Rebalancing
![Rebalancing](images/rebalancing.png)
- Rebalancing occurs whenever the size of the cluster changes(due to failure, deployment, scaling).
- The _Shard Coordinator_ will initiate the _rebalancing_ process.
- It will redistribute the _Shards_ among all available nodes.
    - The goal is to keep an even distribution of _Entities_.
- **Remember:** The _Shard Id_ is critical to ensuring an even distribution.

## Unreachable Nodes
![Unreachable Nodes](images/unreachable_nodes.png)
- _Rebalancing_ can only occur in a healthy cluster.
- This is necessary to ensure _Entities_ are not accidently duplicated.
- Ensure _Unreachable_ nodes are properly removed.
    - Use the _Lightbend Split Brain Resolver_.
    - Or manually remove nodes with _Akka Management_.
    
## Buffering Messages
![Buffering Messages](images/buffering_messages.png)
- When a _Shard_ needs to be _Rebalanced_:
    - The _Coordinator_ informs _Regions_ that a rebalance has started.
    - Messages to an _Entity_ on the moving _Shard_ are buffered.
- Once the _Shard_ has _Rebalanced_, the messages will be delivered.
- **Note:** Message delivery is a _best effort_. It is not guranteed.

## Allocation Strategy
```groovy
least-shard-allocation-strategy {
  rebalance-threshold = 1
  max-simultaneous-rebalance = 3  
}
```
- Shard allocation and rebalancing is controlled by the Shard Allocation Strategy.
- The default implementation is `LeastShardAllocationStrategy`.
- The `rebalance-threashold` must be exceeded before it will rebalance.
- It will only rebalance `max-simultaneous-rebalance` shards at a time.
- This strategy can be replaced with a custom one if necessary.