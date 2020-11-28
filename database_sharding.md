# Database Sharding
![Database Sharding](images/database_sharding.png)
- Databases use a technique called _Sharding_ or _Partitioning_ to provide elasticity and resiliency.
- Records are distributed across nodes using a _Shard Key_ or _Partition Key_.
- A _Database Router_ directs requests to the appropriate _Shard/Partition_.
- **Note:** Queries that go across multiple shards can be negatively impacted.

## Database Sharding and Contention
![Database Sharding and Contention](images/database_sharding_and_contention.png)
- Distributing the records across a cluster helps isolate _contention_.
- Each shard hosts a subset of the overall data.
- Each shard is therefore handling a smaller percentage of the overall load.
- This reduces the bottleneck, and improves _Elasticity_.

## Database Sharding and Failure
![Database Sharding and Failure](images/database_sharding_and_failure.png)
- Sharding in this way also helps to reduce the impact of a _failure_.
- If a machine fails, only a portion of the data becomes unavailable.
- The remaining machines can continue to serve requests for the data they are hosting.
- This reduces the impact of failure, and improves _Resiliency_.

## Shared Databases
![Shared Databases](images/shared_databases.png)
- Despite Sharding, databases still become a bottleneck.
- Operating a database is expensive.
- The database is often shared among many applications.
- Each application increases the load on the database.
- Eventually the database just can't keep up.