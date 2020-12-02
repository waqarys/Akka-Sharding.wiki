# Stateful Systems

## The Database Bottleneck
![Database Bottleneck](images/database_bottleneck.png)
- **Recall:** Earlier we discussed how _stateless systems_ can lead to the database becoming a bottleneck.
- We showed how _caching_ might be used to help reduce that bottleneck, but it results in sacrifices to consistency.
- What if we want to reduce the reliance on the database, while still maintaining strong consistency?

## A Single Source of Truth
![Single Source of Truth](images/single_source_of_truth.png)
- Strong consistency requires a _single source of truth_.
- Akka Cluster Sharding distributes actors across a cluster.
- It guarantees only one instance of the identified actor exists.
- This means that the actor instance can act as a _single source of truth_.

## Stateful System
![Stateful Systems](images/stateless_system_1.png)
- _Stateful_ systems, based on _Cluster Sharding_ provide the following:
    - Load can be distributed across multiple machines in a cluster.
    - State can be cached for fast access with no database read.
    - Strong consistency is guaranteed by sharded actors backed by the _single thread illusion_.
- Allows us to build systems that are more _elastic_, _resilient_ and _responsive_.
- Akka Cluster Sharding can become the foundation of our _Reactive_ systems. 

## No Single Point of Contention
![No Single Point of Contention](images/no_singl_point_of_contention.png)
- Each Sharded Actor handles messages one at a time.
- The Actor represents a point of _contention_.
- However, the contention is distributed across many actors.
- The cluster can be scaled up (or down) as necessary.
- This creates an _Elastic_ system.

## No Single Point Of Failure
![No Single Point Of Failure](images/no_singl_point_of_failure.png)
- Each Sharded Actor exists in only one location in the cluster.
- If that Actor fails, then it becomes unavailable.
- However, only the failed actor(s) is affected.
- it will then be migrated to another cluster member.
- This creates a _Resilient_ system that isolates failures.

