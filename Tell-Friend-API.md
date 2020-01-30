# 3. Tell Friend

## [x] 3.1 Create Link Tell Friend 
    POST /api/v1/tellFriend/createLink
### Form Data:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|playerId|player Id |playerId|Yes|
|blockDeviceUnique|blockDeviceUnique |No||
###### Returns:
```json
{
    "data": {
        "linkListName": "m84SlLDD4lGPd",
        "player": {
            "_id": "5c6cba4299bc0c2254b0902e",
            "tellFriendRewardCount": 0,
            "tellFriendCount": 4,
            "tellFriendRewardDateTime": "2020-01-30T09:04:23.545Z"
        }
    },
    "isSuccess": true
}
```
## [x] 3.2 GET Data Player Tell Friend
    GET /api/v1/tellFriend/{id:player}
###### Returns:
```json
{
    "data": {
        "player": {
            "_id": "5c6cba4299bc0c2254b0902e",
            "tellFriendRewardCount": 0,
            "tellFriendCount": 4,
            "tellFriendRewardDateTime": "2020-01-30T09:04:23.545Z"
        }
    },
    "isSuccess": true
}
```
## [x] 3.3 POST Install Player
    POST /api/v1/tellFriend/installDevice
### Form Data:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|blockDeviceUnique|blockDeviceUnique |No||
###### Returns:
```json
{
    "data": {
        "isSend": true,
        "message": "Success Save Install"
    },
    "isSuccess": true
}
```
## [x] 3.4 POST Edit Reward
    POST /api/v1/tellFriend/editReward
### Form Data:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|playerId|player Id ||Yes||
|tellFriendRewardCount|tellFriendRewardCount ||Yes||
###### Returns:
```json
{
    "data": {
        "message": "Success Update tellFriendRewardCount",
        "player": {
            "_id": "5d0a813399bc0c22540a03be",
            "tellFriendRewardCount": 1,
            "tellFriendCount": 1,
            "tellFriendRewardDateTime": "2020-01-30T09:30:27.923Z"
        }
    },
    "isSuccess": true
}
```