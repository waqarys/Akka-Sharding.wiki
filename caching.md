# Caching

## Caching
![Caching](images/caching.png)
- Caching is sometimes used to reduce the load on the database, and improve performance.
- Data is stores _in-memory_ in a dedicated cache.
- _Write_ operations will update the cache and the database.
- _Read_ operations come from the cache. The database isn't required.

## Caching in a Distributed System
![Caching in Distributed System](images/caching_in_distributed_system.png)
- In a distributed system caching becomes problematic.
- Writes to one cache instance don't propogate to other instances.
- If two or more instances have their own cache, we lose consistency.
- **Remember** consistency requires a single source of truth.

## External Cache
![External Cache](images/external_cache.png)
- An external shared cache such as Redis/Memcached may be used.
- External caches are often shared to reduce maintainence.
- Sharing the cache creates a new bottleneck.
- Sharding the cache may reduce the bottleneck.
- But how do you ensure that the cache and database are updated transactionally?
