### Searching ALL

```
GET /release_management_db/_search
{
  "from" : 0, "size" : 20,
  "query": {
    "match_all": {}
  }
}
```