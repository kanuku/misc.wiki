###### Logging
* Always log before throwing an exception, don't depend on the client for that. It is better to have double lines of code than none.

###### [First class functions]()
###### [Orthogonal](http://twitter.github.io/effectivescala/#Object oriented programming-Traits)
###### [Sentinels and Unifying types.](http://stackoverflow.com/questions/24216788/whats-the-purpose-of-an-empty-trait-in-scala)

##### Know when to Hold'm and when to Fold'm
Throwing exceptions should be avoided when possible. But it is really hard to know when to hold' m and when to throw'm. 
Consider
* What is the program for? For a Library, Server side, frontend?
* The architecture where you are programming as concept of layers. I.e.: 
 * Will the function be called from the the Business Layer, Data Access Layer or in The Web Service layer.
 * In which of those layers are you implementing the function?
 * How critical is it for your application if the function fails? 
  * The application will not be able to work at 100%.
  * The application will not be able to do some important updates.
  * The functionality is not critical at all. We are just posting some events to an event bus(??).



When you doubt wether or not you should throw an exception, take the next steps into account:
* Is the function where I am in returning a result?
 * YES: Then if you can't fulfil the function's expectation, you should either:  
   * 1 - Change the return type to be optional, like in scala: `Option[String]`
   * 2 - Throw an exception
* Is the function where am in not returning a result
* A function that returns a result, should never allow