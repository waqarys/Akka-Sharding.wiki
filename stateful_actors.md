# Stateful Actors
```scala
class MyActor extends Actor {
  private var myState = ...
}
```
- If our Actor works as a single source of truth, then it can manage it's own state.
- Each actor processes only one message at a time in a _Single Thread Illusion_.
- Combined with Cluster Sharding, this provides _Thread-Safe_ state across an entire cluster.
- The only way to access the state is through the single actor instance.
- No other actor in the cluster can be reading or writing the same state.

## Avoiding Database Reads
```scala
class MyActor extends Actor{
  private var myState = ...
  def receive: Receive = {
    case GetState =>
      sender() ! myState
  } 
}
```
- Stateful actors allow us to perform nearly all _reads_ from memory.
- As long as the actor is in memory we have access to it's state.
- Any requests for the state can be fulfilled immediately without requiring the database.

## Handling Writes
```scala
class MyActor extends Actor{
  private var myState = ...
  def receive: Receive = {
    case UpdateState(state) =>
      myState = state
      database.write(state)
  } 
}
```
- _Write_ operations will still need to go to the database in most cases.
- This ensures that if an actor fails or is removed from memory, it can be recovered from the database state.
- The state and database are updated in a single operation.
- Decisions about the _write_ operation can be made using the _in-memory_ state.

## Recovering our State
```scala
class MyActor extends Actor{
  private var myStte = database.read(...)
}
```
- If our actor fails or is terminated for any reason, the _in-memory_ state will be lost.
- The state can be recovered during actor initialization by reading it from the database.
- Ideally this will be the only time you have to read from the database.

##