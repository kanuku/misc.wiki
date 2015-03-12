
[Working with nested paths](http://stackoverflow.com/questions/22099021/spray-routing-multiple-depth-paths)

```scala
# Test non empty result
    "Search [GET /v1/search] nonEmpty" in {
      Get("/v1/search") ~> searchRoute ~> check {
        body.nonEmpty
      }
    }
```