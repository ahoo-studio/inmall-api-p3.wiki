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
| tag|tag |No | 0 | No

###### Returns:
```json
{
    "data": {
        "_id": "5e4cb4ff3f03ee9ef46ce067",
        "activityType": "Used",
        "created_at": "2020-02-19T04:09:35.061Z",
        "iconType": 1,
        "item": {
            "_id": "5bf51b1c9dc6d624f7398182",
            "itemAssertImageSlot1": "5c5d4117529e6.png",
            "itemAssertImageSlot2": "",
            "itemName": {
                "chi1": "French fries",
                "chi2": "French fries",
                "eng": "French fries",
                "thai": "เฟรนช์ฟรายส์"
            }
        },
        "itemId": "5bf51b1c9dc6d624f7398182",
        "line1": "line1",
        "line2": "line2",
        "line3": "line3",
        "line4": "line4",
        "playerId": "5d038a3299bc0c225406b917",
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
        "tag": "Vouchers"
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
|tag|tag|No||
###### Returns:
```json
{
    "data": {
        "historyPlayer": [
            {
                "_id": "5e4cb4ff3f03ee9ef46ce067",
                "activityType": "Used",
                "created_at": "2020-02-19T04:09:35.061Z",
                "iconType": 1,
                "item": {
                    "_id": "5bf51b1c9dc6d624f7398182",
                    "itemAssertImageSlot1": "5c5d4117529e6.png",
                    "itemAssertImageSlot2": "",
                    "itemName": {
                        "chi1": "French fries",
                        "chi2": "French fries",
                        "eng": "French fries",
                        "thai": "เฟรนช์ฟรายส์"
                    }
                },
                "itemId": "5bf51b1c9dc6d624f7398182",
                "line1": "line1",
                "line2": "line2",
                "line3": "line3",
                "line4": "line4",
                "playerId": "5d038a3299bc0c225406b917",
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
                "tag": "Vouchers"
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