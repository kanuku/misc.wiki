### Searching ALL

```json
GET /release_management_db/_search
{
  "from" : 0, "size" : 20,
  "query": {
    "match_all": {}
  }
}
```
---
### Search for Greather Than or Equal date(field)
```json
GET /release_management/_search
{
  "from": 0,
  "size": 20,
  "query": {
    "bool": {
      "must": [
        {
          "range": {
            "iso_releasedate": {
              "gte": "2018-02-17T01:00:00.000Z"
            }
          }
        } 
      ]
    }
  }
}
```