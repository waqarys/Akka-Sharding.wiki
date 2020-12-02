# Avoiding Blocking
```scala
class MyNonBlockingDatabase{
  def write(state: MyState): Future[Done]
  def read(id: MyId): Future[MyState]
}
```
- Database operations are usually blocking.
- It's a good practice to avoid _blocking_ inside actors.
- This requires us to create wrappers around our database using actors or futures.

## Using Non-Blocking Interfaces
```scala
class MyActor extends Actor with Stash {
  var state: Option[State] = None
  
  nonBlockingDB.read(id).map(state => StateLoaded(state)).pipeTo(self)

  def receive: Receive = loading

  def loading: Receive = {
    case StateLoaded(s) =>
      state = Some(s)
      unstashAll
      context.become(running)
    case Status.failure(ex) => //Oops. What should we do?
    case _ => 
      stash()
  }
}
```
- A _non-blocking_ interface requires more care.
- We can't process messages until the operation completes.
- Messages can be _stashed_ until the operation is finished.
- What happens if the asynchronous operations fail?

## Handling Failure
```scala
def running: Receive = {
  case UpdateState(s) =>
    nonblockingdb.write(s).map(_ => StateUpdated(S)).pipeTo(self)
    context.becoming(updating)
}

def updating: Receive = {
  case StateUpdated(s) =>
    state = s
    unstashAll
    context.become(running)
  case Status.failure(ex) => throw ex //Throw the exception
  case _ => stash()
}
```
- Be careful when handling failure with a _non-blocking_ interface.
- If the database write fails, state will be inconsistent.
- Failing the actor will restart it (by default).
- This will re-initialize the state (usually from the database).
- This ensures our actor maintains _strong consistency_.