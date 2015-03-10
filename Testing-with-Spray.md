

```scala
# Test non empty result
    "Search [GET /v1/search] nonEmpty" in {
      Get("/v1/search") ~> searchRoute ~> check {
        body.nonEmpty
      }
    }
```