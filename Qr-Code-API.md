# 4. QrCode API

### 4.1 POST QrCode API 
*    GET /api/v1/qrCode/addQrCodePlayer
### Form Data:
| Field | Description | Optional |Default
| --- | -------------|---|---|
|playerId|player Id |playerId|Yes|
###### Returns:
```json
{
    "data": {
        "coin": 530,
        "isScan": false
    },
    "isSuccess": true
}
```