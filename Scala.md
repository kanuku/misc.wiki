

#### Scala blogs

[The Neophyte's Guide to Scala ](http://danielwestheide.com/scala/neophytes.html)
```scala
apply
isDefinedAt

Partial Functions have a flaw, they don't 


```

[folds and maps, right and left](http://oldfashionedsoftware.com/2009/07/30/lots-and-lots-of-foldleft-examples/)

#### Collections Methods
```scala
map 
flatMap 
filter
foldLeft 
foldRight

```
##### Scala test
[Testing in parallel](http://stackoverflow.com/questions/20925352/scalatest-assert-exceptions-in-failed-futures-non-blocking)

Testing with Futures
[Examples](http://stackoverflow.com/questions/27750244/how-to-test-methods-that-return-future)

##### OPTIONS TRY AND EITHER

[blog](http://blog.xebia.com/2015/02/18/try-option-or-either/)

```scala
############################ OPTION ############################
Option basically means that a value can be absent and is mostly used as a 
wrapper around the returning type of a method. 
For example when looking up a value in a database the result could be empty. 
In this case you should avoid returning null here or throwing an NotFound exception. 
In Scala you will typically use the Option[T] type to return Some(value) when the 
value is found and None when the value is absent or an Error occured which
the client shouldn't know about.

```

```sh
############################ EITHER ############################
A special type of error that can occur is the absence of some value. 
For example when looking up a value in a database or a List you can 
use the find method. When implementing this in Java the common solution 
(at least until Java 7) would be to return null when a value cannot be 
found or to throw some version of the NotFound exception. In Scala you 
will typically use the Option[T] type, returning Some(value) when the 
value is found and None when the value is absent or an Error occured which
the client doesn't need to know of.
```


#### Covariance
**Covariance, Invariance and Contranvariance** is about certain rules or guarantees related to:  
 * The relationship between types and subtypes
 * Conversion of one type to another
 * How those rules should be applied in a programming language

The theory behind it is called **category** and is an algebraic structure that makes this [category](https://en.wikipedia.org/wiki/Category_%28mathematics%29)
This 

##### Functors


##### Covariant
Arrays in Java are covariant because
