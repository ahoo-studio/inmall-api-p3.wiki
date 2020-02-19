# 2. History Player API

### 2.1 Set Data  History Player
*    POST /api/v1/historyPlayer/add
###### Form Data:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---|---|
| playerId |playerId |No | 0 | No
| shopId |shopId |No | 0 | Yes
| itemId |itemId |No | 0 | Yes
| line1 |line1 |No | 0 | Yes
| line2 |line2 |No | 0 | Yes
| line3 |line3 |No | 0 | Yes
| line3 |line3 |No | 0 | Yes
| activityType|activityType |No | 0 | No
| iconType|iconType |No | 0 | No

###### Returns:
```json
{
    "data": {
        "_id": "5e327fa53f03ee68fbcbdc38",
        "activityType": "Used",
        "created_at": "2020-01-30T07:03:01.181Z",
        "detail": "a",
        "iconType": 2,
        "playerId": "5d21ccdebee077978cbeacda",
        "shopId": "5be00fbf9dc6d6596c516cb3",
        "title": "a"
    },
    "isSuccess": true
}
```

### 2.2 Get Data  History Player
   GET /api/v1/historyPlayer/list/{playerId:string}
### Query parameters:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|activityType|activityType|Yes||
|iconType|iconType|Yes||
###### Returns:
```json
{
    "data": {
        "historyPlayer": [
            {
                "_id": "5e327fa53f03ee68fbcbdc38",
                "activityType": "Used",
                "created_at": "2020-01-30T07:03:01.181Z",
                "detail": "a",
                "iconType": 2,
                "playerId": "5d21ccdebee077978cbeacda",
                "shop": {
                    "_id": "5be00fbf9dc6d6596c516cb3",
                    "filenameLogo1": "5d157bca022e5.jpg",
                    "shopName": {
                        "chi1": "麦当劳",
                        "chi2": "麥當勞",
                        "eng": "McDonald's",
                        "thai": "แมคโดนัลด์"
                    }
                },
                "shopId": "5be00fbf9dc6d6596c516cb3",
                "title": "a"
            }
        ],
        "pageIndex": -1,
        "pageLimit": -1,
        "pages": 1,
        "paging": {
            "next": "",
            "previous": ""
        }
    },
    "isSuccess": true
}
```