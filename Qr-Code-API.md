# 4. QrCode API

### 4.1 POST QrCode API 
*    POST /api/v1/qrCode/addQrCodePlayer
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
### 4.2 GET QrCode API 
*    POST /api/v1/qrCode/{qrCode:string}
###### Returns:
```json
{
    "data": {
        "_id": "5e2ea0a14ffb941a1c5309d2",
        "bodyMessage": {
            "chi1": "",
            "chi2": "",
            "eng": "",
            "thai": ""
        },
        "code": "abcd",
        "codeText": "Test Single Shop and Multiple Shop\r\nCentral Rama 9",
        "coin": 10,
        "coinInclude": 10,
        "created_at": "2020-01-27T08:34:41Z",
        "isActive": true,
        "isAllShop": false,
        "items": [
            {
                "_id": "5d52908d4ffb94069132e403",
                "callSms": "",
                "coin": 0,
                "created_at": "2019-08-13T10:27:25Z",
                "diamond": 2999,
                "isActive": true,
                "isHighlightSellItem": false,
                "isReachDateTime": false,
                "isStore": false,
                "itemAssertImageSlot1": "5d52908d02803.png",
                "itemAssertImageSlot2": "5d52908d1cb14.png",
                "itemAssertVersion": 1,
                "itemCategoryId": "5c232f559dc6d63a74311eb2",
                "itemCondition": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "itemDetail": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "Terms of use of coupon\r\n1. Discount 100 baht when buying shoes at Mocktail's, Floor 2, Zen zone, CentralWorld\r\n2. Please show the coupon to the staff before paying\r\n3. Cannot be used in conjunction with other promotions or discount cards\r\n4. Coupon valid until 31 August 2019",
                    "thai": "เงื่อนไขการใช้คูปอง \r\n1. ใช้เป็นส่วนลดมูลค่า 100 บาทเมื่อซื่อสินค้าในร้านรองเท้า Mocktail's ที่สาขา ZEN ชั้น 2 @CentralWorld\r\n2. โปรดโชว์คูปองให้พนักงานก่อนชำระสินค้า\r\n3. ไม่สามารถใช้ร่วมกับสินค้าราคาพิเศษของแบรนด์\r\n4. ใช้ได้ตั้งแต่วันนี้ ถึง 31 สิงหาคม 62 เท่านั้น"
                },
                "itemDetailEffect": "{\"TYPE\":\"Coupon\",\"SHOP_CODE\":\"Mocktail's\"}",
                "itemName": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "Discount 100  Baht for buying shoes at Mocktail's @ZEN",
                    "thai": "ส่วนลดจากร้านรองเท้า Mocktail's @ZEN 100 บาท"
                },
                "itemOrder": 0,
                "itemStoreDetail": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "itemStoreName": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "",
                    "thai": ""
                },
                "mainTab": [
                    "Diamond"
                ],
                "nameReport": "ส่วนลดจากร้านรองเท้า Mocktail's @ZEN 100 บาท",
                "partnerTypeId": [
                    "5d9c1fa94ffb949fb23319b2"
                ],
                "shopId": [],
                "subTab": [
                    "Premium"
                ],
                "updated_at": "2019-08-13T10:27:47Z"
            }
        ],
        "shops": [
            {
                "_id": "5de7b0114ffb94b0c15fa2f2",
                "address": {
                    "chi1": null,
                    "chi2": null,
                    "eng": "9/9 Rama 9 Road, Huai Khwang, Bangkok 10310",
                    "thai": "9/9  ถนนพระราม9 ห้วยขวาง  ห้วยขวาง  กรุงเทพ 10310"
                },
                "created_at": "2019-12-04T13:09:37Z",
                "filenameLogo1": "5de7b0117b77a.jpg",
                "isActive": true,
                "isPromotionAvailable": false,
                "isSponser": false,
                "location": {
                    "coordinates": [
                        100.5659623,
                        13.75875273
                    ],
                    "type": "Point"
                },
                "mainTypes": [
                    "Shopping"
                ],
                "mallFloorId": "5dc3d68e4ffb94793b15dc55",
                "mapReach": 5,
                "monsterRating": 0,
                "order": 0,
                "shopAssertId": "5be02c8e9dc6d65acf69f2e4",
                "shopCategoryId": [
                    "5bdbc30e9dc6d63c0d1cdb92"
                ],
                "shopDetail": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "Stationery shop",
                    "thai": "ร้านอุปกรณ์เครื่องเขียน"
                },
                "shopName": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "Somjai",
                    "thai": "สมใจ"
                },
                "shopTel": "02 108 3159",
                "shopUrl": "website somjai,https://www.somjainuk.com/",
                "updated_at": "2019-12-04T13:09:51Z",
                "workingTime": {
                    "chi1": null,
                    "chi2": null,
                    "eng": "Open Everyday 10.00 AM - 08.00 PM",
                    "thai": "เปิดทุกวัน 10.00 - 20.00 น."
                }
            }
        ],
        "titleMessage": {
            "chi1": "Mission complete  {0} \r\n10 Coin",
            "chi2": "Mission complete  {0} \r\n10 Coin",
            "eng": "Mission complete  {0} \r\n10 Coin",
            "thai": "Mission complete  {0} \r\n10 Coin"
        },
        "updated_at": "2020-01-30T10:20:04Z"
    },
    "isSuccess": true
}
```