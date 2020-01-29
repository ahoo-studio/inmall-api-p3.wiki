# 1. News API

### 1.1 Get data moonser coupon
*    GET /api/v1/news/monsterCoupon/{playerId:string}?itemCategoryId={itemCategoryId:string}
###### Query parameters:
| Field | Description | Optional | Default | Auth
| --- | -------------|---|---|---|
| itemCategoryId |itemCategoryId |No | 0 | Yes
###### Returns:
```json
{
    "data": {
        "news": [
            {
                "_id": "5d5b7e6f4ffb948914355112",
                "created_at": "2019-08-20T05:00:31Z",
                "expiredDateTime": "2019-08-20T00:00:00Z",
                "filenameImage1": "5d5b7e6f54c40.png",
                "filenameImage2": "5d5b7e6f5ac0d.png",
                "isHighlight": true,
                "isNearBy": true,
                "isReachDateTime": true,
                "location": {
                    "coordinates": [
                        100.53964693776,
                        13.746579114997
                    ],
                    "type": "Point"
                },
                "mainTypes": [
                    "Eating"
                ],
                "mall": {
                    "_id": "5be3b31d9dc6d66225787c49",
                    "created_at": "2018-11-08T03:53:01Z",
                    "filenameLogo1": "5c25da525a87a.png",
                    "filenameLogo2": "5c25da525abd4.png",
                    "indoorDistanceFromInterest": 200,
                    "indoorStartFloor": 0,
                    "isActive": true,
                    "isFixedBugFloor": false,
                    "isSponser": true,
                    "location": {
                        "coordinates": [
                            100.53906977177,
                            13.746430145666
                        ],
                        "type": "Point"
                    },
                    "mallAddress": {
                        "chi1": "",
                        "chi2": "",
                        "eng": "999/9 Rama I Road, Pathum Wan, Bangkok, Thailand",
                        "thai": "999/9 ถนน พระรามที่ ๑ แขวง ปทุมวัน เขต ปทุมวัน กรุงเทพมหานคร 10330"
                    },
                    "mallDetail": {
                        "chi1": "",
                        "chi2": "",
                        "eng": "",
                        "thai": ""
                    },
                    "mallName": {
                        "chi1": "",
                        "chi2": "",
                        "eng": "CentralwOrld",
                        "thai": "เซ็นทรัลเวิลด์"
                    },
                    "mapIndoorId": "EIM-b69e7c9d-a5be-447e-9fbb-e2ef72bec889",
                    "order": 0,
                    "updated_at": "2019-11-28T03:56:24Z"
                },
                "mallFloor": {
                    "_id": "5bf3c62d9dc6d617f2484022",
                    "created_at": "2018-11-20T08:30:37Z",
                    "mallFloorDetail": {
                        "chi1": "",
                        "chi2": "",
                        "eng": "CentralWorld, Floor 6",
                        "thai": "เซ็นทรัลเวิร์ล, ชั้น 6"
                    },
                    "mallFloorName": {
                        "chi1": "",
                        "chi2": "",
                        "eng": "CentralWorld, Floor 6",
                        "thai": "เซ็นทรัลเวิร์ล, ชั้น 6"
                    },
                    "mallId": "5be3b31d9dc6d66225787c49",
                    "mapIndoorFloorData": "7",
                    "mapIndoorFloorKey": "CentralWorld, Floor6",
                    "updated_at": "2019-08-21T11:12:00Z"
                },
                "newsActive": true,
                "newsDetail": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "Buy 1 Get 2 When ordering XOHO Fried Rice or XO Fried Rice + Free Mini Water Shrimp Dumplings and Chrysanthemum Water",
                    "thai": "ซื้อ 1 แถม 2 เมื่อสั่งข้าวผัด XOHO หรือ ข้าวผัด XO + ฟรี เกี๊ยวกุ้งน้ำ มินิ และน้ำเก๊กฮวย"
                },
                "newsName": {
                    "chi1": "",
                    "chi2": "",
                    "eng": "Buy 1 Get 2 + Free...",
                    "thai": "ซื้อ 1 แถม 2 + ฟรี ..."
                },
                "newsType": {
                    "_id": "5b8dd237aaea3c3fa4560211",
                    "created_at": "2018-09-04T00:30:47.736Z",
                    "newsTypeDetail": {
                        "chi1": "Promotion",
                        "chi2": "Promotion",
                        "eng": "Promotion",
                        "thai": "Promotion"
                    },
                    "newsTypeName": {
                        "chi1": "Promotion",
                        "chi2": "Promotion",
                        "eng": "Promotion",
                        "thai": "Promotion"
                    },
                    "order": 1,
                    "updated_at": "2019-01-21T07:25:54Z"
                },
                "order": 0,
                "shop": {
                    "_id": "5bf4d5579dc6d61deb78baf2",
                    "address": {
                        "chi1": null,
                        "chi2": null,
                        "eng": "Floor 6, 999/9 Rama I Rd, Khwaeng Pathum Wan, Khet Pathum Wan, Krung Thep Maha Nakhon 10330",
                        "thai": "ชั้น 6, 999/9 ถนนพระราม 1 แขวงปทุมวัน เขตปทุมวัน กรุงเทพมหานคร 10330"
                    },
                    "channel": [
                        {
                            "_id": "5c985d0a3f03eec7210178a5",
                            "capacity": 5,
                            "channelName": "6519460219",
                            "channelPassword": "password",
                            "createAt": "2019-03-25T04:46:02.653Z",
                            "isAuto": true,
                            "joinChannel": [
                                {
                                    "_id": "5d8894c83f03eee8b1a9ef44",
                                    "channelId": "5c985d0a3f03eec7210178a5",
                                    "createAt": "2019-09-23T09:47:52.994Z",
                                    "joinDateTime": "2019-09-23T09:47:52.994Z",
                                    "mPlayerId": {
                                        "_id": "5d12f6783f03eec270555602",
                                        "createAt": "2019-06-26T04:37:12.353Z",
                                        "lastModified": "2019-11-12T08:30:03.485Z",
                                        "mDefaultId": "5bda635c9dc6d62c7e467dd3",
                                        "mPlayerExpDatetime": "2019-06-26T04:37:12.353Z",
                                        "mPlayerFoodDatetime": "2019-06-26T04:37:12.353Z",
                                        "mPlayerHabit": 0,
                                        "mPlayerHappinessDatetime": "2019-11-12T08:30:03.484Z",
                                        "mPlayerHappyId": "5bf51b1c9dc6d624f7398182",
                                        "mPlayerHealthDatetime": "2019-06-26T04:37:12.353Z",
                                        "mPlayerLastDateTime": "2019-06-26T04:37:12.353Z",
                                        "mPlayerMessage": "",
                                        "mPlayerName": "Timmy L.2",
                                        "mPlayerNewDateTime": "2019-06-26T04:37:12.353Z",
                                        "mPlayerQuest1Datetime": "2019-06-26T04:37:12.353Z",
                                        "mPlayerQuest2Datetime": "2019-06-26T04:37:12.353Z",
                                        "mPlayerQuest3Datetime": "2019-06-26T04:37:12.353Z",
                                        "mPlayerStatusExp": 0,
                                        "mPlayerStatusFood": 0,
                                        "mPlayerStatusHappiness": 1,
                                        "mPlayerStatusHealth": 0,
                                        "mPlayerStatusQuest1": 0,
                                        "mPlayerStatusQuest2": 0,
                                        "mPlayerStatusQuest3": 0,
                                        "playerId": "5c6ce5c099bc0c2254b09cd9"
                                    },
                                    "playerId": "5c6ce5c099bc0c2254b09cd9"
                                }
                            ],
                            "maxCapacity": 25,
                            "shopId": "5bf4d5579dc6d61deb78baf2"
                        }
                    ],
                    "created_at": "2018-11-21T03:47:35Z",
                    "filenameLogo1": "5ca6e004999eb.jpg",
                    "isActive": true,
                    "isPromotionAvailable": true,
                    "isSponser": false,
                    "lastModified": "2019-11-28T16:25:12.847Z",
                    "location": {
                        "coordinates": [
                            100.53964693776,
                            13.746579114997
                        ],
                        "type": "Point"
                    },
                    "mainTypes": [
                        "Eating"
                    ],
                    "mallFloorId": "5bf3c62d9dc6d617f2484022",
                    "mapReach": 5,
                    "monsterRating": 0,
                    "monstersCount": 1,
                    "order": 1,
                    "shopAssertId": "5bf28b7f9dc6d610334630d3",
                    "shopCategoryId": [
                        "5bc80050fe13591498001fa2"
                    ],
                    "shopDetail": {
                        "chi1": "XOHO Chinese Cafe",
                        "chi2": "XOHO Chinese Cafe",
                        "eng": "XOHO Chinese Cafe",
                        "thai": "ร้านอาหารจีนคุณภาพภัตตาคาร ในราคาที่จับต้องได้"
                    },
                    "shopName": {
                        "chi1": "Xoho",
                        "chi2": "Xoho",
                        "eng": "XOHO Chinese Cafe",
                        "thai": "โซโห"
                    },
                    "shopTel": "02 117 3266",
                    "shopUrl": "Website XOHO Chinese Cafe,https://www.facebook.com/XOHO-Chinese-Cafe-190085061616198/",
                    "updated_at": "2019-12-04T17:19:53Z",
                    "workingTime": {
                        "chi1": null,
                        "chi2": null,
                        "eng": "Open Everyday 10.00 AM - 10.00 PM",
                        "thai": "ทุกวันจันทร์ - อาทิตย์ เวลา 10.00 - 22.00 น."
                    }
                },
                "shopId": "5bf4d5579dc6d61deb78baf2",
                "startDateTime": "2019-08-31T00:00:00Z",
                "updated_at": "2019-08-20T05:03:44Z"
            }
        ]
    },
    "isSuccess": true
}
```