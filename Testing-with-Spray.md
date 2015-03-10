
```scala
#### Test non empty result
 Get("/v1/search") ~> searchRoute ~> check {
        marshal(entity) === Test.result
      }
```