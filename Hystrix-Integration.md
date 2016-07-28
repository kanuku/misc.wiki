### Hystrix advantages
 * Helps providing low latency and fault tolerance by:  
  * Stopping cascading failures.   
  * Providing fallbacks and graceful degradation.    
  * Failing fast and recovering rapid.   

Thread and semaphore isolation with circuit breakers.


### Commands

###### When to use the HystrixCommand?
Construct a HystrixCommand object if the dependency is expected to return a single response.

###### When to use the HystrixObservableCommand?
Construct a HystrixObservableCommand object if the dependency is expected to return an Observable that emits responses.

