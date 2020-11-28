# Stateless Systems

## Understanding Stateless
![Understanding Stateless](images/understanding_stateless.png)
- In a _Stateless_ applciation, requests must be self contained.
    - They contain all required data to complete the request.
- Requests can be processed on any instance of the application.
    - They don't rely on the _state_ of previous requests.
    
## State in a Stateless System
![State in a Stateless System](images/stateless_system.png)
- Most _Stateless_ system aren't truly stateless.
- Some _State_ is contained in a database.
- A _Write_ operation will update the database.
- A _Read_ operation will return the result of the previous write.
- In this way they do in fact maintain _State_ over time.

## Strong Consistency
![Strong Consistency](images/strong_consistency.png)
- To provide consistent results from all the instances, _Stateless_ systems use _Strong Consistency_.
- _Strong Consistency_ requires:
    - Every request to an application will return the current state.
    - Requests to multiple instances will all return the same value.
- Maintaining this consistency requires a single source of truth, usually the database.

## A Single Point of Contention
![Contention](images/contention.png)
- A single source of truth means a single point of _contention_.
- Every request (read or write) must go to the source.
- The source of truth becomes a bottleneck.

## A Single Point of Failure
![Single Point of Failure](images/failure.png)
- A single source of truth is also a single point of _failure_.
- If the source of truth is unavailable, we can't serve any requests.
- Our application becomes unresponsive.