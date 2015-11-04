

###### [First class functions]()
###### [Orthogonal](http://twitter.github.io/effectivescala/#Object oriented programming-Traits)
###### [Sentinels and Unifying types.](http://stackoverflow.com/questions/24216788/whats-the-purpose-of-an-empty-trait-in-scala)

##### Throwing exceptions
Throwing exceptions should be avoided when possible. When you doubt wether or not you should throw an exception, take the next steps into account:
* Is the function where I am in returning a result?
 * YES: Then if you can't fulfil the function's expectation, you should either:
   * 1 - Change the return type to be optional, like in scala: `Option[String]`
   * 2 - Throw an exception
* Is the function where am in not returning a result
* A function that returns a result, should never allow