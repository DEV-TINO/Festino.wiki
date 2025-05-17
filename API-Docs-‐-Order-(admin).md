# API Documentation

## Endpoints

### 1.Get All Table Orders
**\- 테이블 주문 현황 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/table/{date}`
  - `date` : `1`, `2`, `3` 중 하나의 수 (ex. date=1)
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orderList`: Order (orderId, orderType, tableNum, servedCount, totalCount)
    - `orderId`: UUID
    - `orderType` : String
    - `tableNum`: Integer
    - `servedCount`: Integer
    - `totalCount`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "orderList": [
        {
            "orderId": "2b8dcf69-5237-4ab0-93e5-918561177cf1",
            "orderType": "COOKING",
            "tableNum": 5,
            "servedCount": 0,
            "totalCount": 0
        }
    ],
    "message": "테이블 주문 현황 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": true,
    "message": "테이블 주문 현황 조회 시 DAO 검색 실패",
    "orderInfo": null
}
```

### 2.Get Detail Order
**\- 주문 상세 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/{orderId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orderInfo` Order (orderId, orderNum, tableNum, userName, phoneNum, totalPrice, menuList)
    - `orderId`: UUID
    - `orderNum` : Integer
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `totalPrice`: Integer
    - `menuList`: Menu (menuName, menuPrice, menuCount)
      - `menuName`: String
      - `menuCount`: Integer
      - `menuPrice`: Integer
- **Response Success Example:**
```json
{
{
    "success": true,
    "orderInfo": {
        "orderId": "2b8dcf69-5237-4ab0-93e5-918561177cf1",
        "orderNum": 1,
        "tableNum": 5,
        "userName": "이승민",
        "phoneNum": "01022221111",
        "totalPrice": 11000,
        "menuList": [
            {
                "menuName": "치즈닭꼬치",
                "menuPrice": 1000,
                "menuCount": 4
            },
            {
                "menuName": "돈까스",
                "menuPrice": 7000,
                "menuCount": 1
            }
        ]
    },
    "message": "주문 상세 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "message": "주문 상세 조회 시 DAO 검색 실패",
    "orderInfo": null
}
```

### 3.Get All Orders
**\- 전체 주문 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/all/{date}`
  - `date` : `1`, `2`, `3` 중 하나의 수 (ex. date=1)
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orderList`: Order (orderId, orderType, orderNum, tableNum, userName, phoneNum, totalPrice, menuList)
    - `orderId`: UUID
    - `orderType` : String
    - `orderNum` : Integer
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `totalPrice`: Integer
    - `menuList`: Menu (menuName, menuPrice, menuCount)
      - `menuName`: String
      - `menuCount`: Integer
      - `menuPrice`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "orderList": [
        {
            "orderId": "2f6a7a9a-f7aa-4041-afa7-6d1803f2fd0d",
            "orderType": "WAIT_DEPOSIT",
            "orderNum": 12,
            "tableNum": 5,
            "userName": "이희연",
            "phoneNum": "01012121212",
            "totalPrice": 11000,
            "menuList": [
                {
                    "menuName": "치즈닭꼬치",
                    "menuPrice": 4000,
                    "menuCount": 4
                },
                {
                    "menuName": "돈까스",
                    "menuPrice": 7000,
                    "menuCount": 1
                }
            ]
        },
        {
            "orderId": "5cfff819-f2ad-4f3f-9fb5-12bb2f88e064",
            "orderType": "COOKING",
            "orderNum": 1,
            "tableNum": 5,
            "userName": "이승민",
            "phoneNum": "01022221111",
            "totalPrice": 11000,
            "menuList": [
                {
                    "menuName": "치즈닭꼬치",
                    "menuPrice": 1000,
                    "menuCount": 4
                },
                {
                    "menuName": "돈까스",
                    "menuPrice": 7000,
                    "menuCount": 1
                }
            ]
        }
    ],
    "message": "전체 주문 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "message": "전체 주문 조회 시 DAO 검색 실패",
    "orderInfo": null
}
```


### 4.Get All Now Orders
**\- 실시간 주문 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/now/all/{date}`
  - `date` : `1`, `2`, `3` 중 하나의 수 (ex. date=1)
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `nowInfo` : NowInfo (waitDepositList, cookingList, finishList)
    - `waitDepositList`: Order (orderId, orderNum, tableNum, userName, phoneNum, totalPrice, menuList)
      - `orderId`: UUID
      - `orderNum` : Integer
      - `tableNum`: Integer
      - `userName`: String
      - `phoneNum`: String
      - `totalPrice`: Integer
      - `menuList`: Menu (menuName, menuPrice, menuCount)
        - `menuName`: String
        - `menuCount`: Integer
        - `menuPrice`: Integer
    - `cookingList` : Menu (menuId, menuName, tableCount, totalRemainCount, cookList)
      - `menuId` : UUID (unique)
      - `menuName` : String
      - `tableCount` : Integer
      - `totalRemainCount` : Integer
      - `cookList` : Cook (cookId, tableNum, totalCount, servedCount)
        - `cookId` : UUID (unique)
        - `tableNum` : Integer
        - `totalCount` : Integer
        - `servedCount` : Integer
    - `finishList`: Order (orderId, orderNum, tableNum, userName, phoneNum, totalPrice, menuList)
      - `orderId`: UUID
      - `orderNum` : Integer
      - `tableNum`: Integer
      - `userName`: String
      - `phoneNum`: String
      - `totalPrice`: Integer
      - `menuList`: Menu (menuName, menuPrice, menuCount)
        - `menuName`: String
        - `menuCount`: Integer
        - `menuPrice`: Integer
- **Response Success Example:**
```json
{
    "nowInfo": {
        "waitDepositList": [
            {
                "orderId": "2f6a7a9a-f7aa-4041-afa7-6d1803f2fd0d",
                "orderNum": 12,
                "tableNum": 5,
                "userName": "이희연",
                "phoneNum": "01012121212",
                "totalPrice": 11000,
                "menuList": [
                    {
                        "menuName": "치즈닭꼬치",
                        "menuPrice": 4000,
                        "menuCount": 4
                    },
                    {
                        "menuName": "돈까스",
                        "menuPrice": 7000,
                        "menuCount": 1
                    }
                ]
            },
            {
                "orderId": "a6ffd269-4aa2-4ad0-8f74-63a2733582b7",
                "orderNum": 18,
                "tableNum": 0,
                "userName": "dd",
                "phoneNum": "01011112222",
                "totalPrice": 57000,
                "menuList": [
                    {
                        "menuName": "오뎅탕",
                        "menuCount": 1,
                        "menuPrice": 12000
                    },
                    {
                        "menuName": "스테이크",
                        "menuCount": 3,
                        "menuPrice": 45000
                    }
                ]
            }
        ],
        "cookingList": [
            {
                "menuId": "61af2f1d-44c7-4f6e-92fb-11cb225f1162",
                "menuName": "탕후루",
                "tableCount": 0,
                "totalRemainCount": 0,
                "cookList": []
            },
            {
                "menuId": "63767352-db53-46ca-8e33-220e2cb973e3",
                "menuName": "만두",
                "tableCount": 1,
                "totalRemainCount": 1,
                "cookList": [
                    {
                        "servedCount": 0,
                        "cookId": "ad7eaf2d-be2a-4af3-98b8-33fa53c2364c",
                        "tableNum": 2,
                        "totalCount": 1
                    },
                    {
                        "servedCount": 3,
                        "cookId": "bd7eaf2d-be2a-4af3-98b8-33fa53c2364c",
                        "tableNum": 2,
                        "totalCount": 5
                    }
                ]
            },
            {
                "menuId": "217ba9a3-71e1-401b-8373-471b5aa2b839",
                "menuName": "스테이크",
                "tableCount": 0,
                "totalRemainCount": 0,
                "cookList": []
            }
        ],
        "finishList": [
            {
                "orderId": "8f8afa97-797c-4506-9a46-b9543d554a9b",
                "orderNum": 7,
                "tableNum": 5,
                "userName": "이희연",
                "phoneNum": "01012121212",
                "totalPrice": 11000,
                "menuList": [
                    {
                        "menuName": "치즈닭꼬치",
                        "menuPrice": 1000,
                        "menuCount": 4
                    },
                    {
                        "menuName": "돈까스",
                        "menuPrice": 7000,
                        "menuCount": 1
                    }
                ]
            }
        ]
    },
    "success": true,
    "message": "실시간 주문 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "message": "실시간 주문 조회 시 DAO 검색 실패",
    "orderInfo": null
}
```

### 5.Get All Wait-deposit Orders
**\- 입금대기 주문 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/deposit/all/{date}`
  - `date` : `1`, `2`, `3` 중 하나의 수 (ex. date=1)
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `waitDepositList`: Order (orderId, orderNum, tableNum, userName, phoneNum, totalPrice, menuList)
    - `orderId`: UUID
    - `orderNum` : Integer
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `totalPrice`: Integer
    - `menuList`: Menu (menuName, menuPrice, menuCount)
      - `menuName`: String
      - `menuCount`: Integer
      - `menuPrice`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "waitDepositList": [
        {
            "orderId": "2f6a7a9a-f7aa-4041-afa7-6d1803f2fd0d",
            "orderNum": 12,
            "tableNum": 5,
            "userName": "이희연",
            "phoneNum": "01012121212",
            "totalPrice": 11000,
            "menuList": [
                {
                    "menuName": "치즈닭꼬치",
                    "menuPrice": 4000,
                    "menuCount": 4
                },
                {
                    "menuName": "돈까스",
                    "menuPrice": 7000,
                    "menuCount": 1
                }
            ]
        },
        {
            "orderId": "a6ffd269-4aa2-4ad0-8f74-63a2733582b7",
            "orderNum": 18,
            "tableNum": 0,
            "userName": "dd",
            "phoneNum": "01011112222",
            "totalPrice": 57000,
            "menuList": [
                {
                    "menuName": "오뎅탕",
                    "menuCount": 1,
                    "menuPrice": 12000
                },
                {
                    "menuName": "스테이크",
                    "menuCount": 3,
                    "menuPrice": 45000
                }
            ]
        }
    ],
    "message": "입금대기 주문 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "message": "전체 주문 조회 시 DAO 검색 실패",
    "orderInfo": null
}
```


### 6.Get All Cooking Orders
**\- 조리중 주문 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/cooking/all/{date}`
  - `date` : `1`, `2`, `3` 중 하나의 수 (ex. date=1)
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `cookingList` : Menu (menuId, menuName, tableCount, totalRemainCount, cookList)
    - `menuId` : UUID (unique)
    - `menuName` : String
    - `tableCount` : Integer
    - `totalRemainCount` : Integer
    - `cookList` : Cook (cookId, tableNum, totalCount, servedCount)
      - `cookId` : UUID (unique)
      - `tableNum` : Integer
      - `totalCount` : Integer
      - `servedCount` : Integer
- **Response Success Example:**
```json
{
    "success": true,
    "message": "조리중 주문 조회 성공",
    "cookingList": [
        {
            "menuId": "61af2f1d-44c7-4f6e-92fb-11cb225f1162",
            "menuName": "탕후루",
            "tableCount": 0,
            "totalRemainCount": 0,
            "cookList": []
        },
        {
            "menuId": "63767352-db53-46ca-8e33-220e2cb973e3",
            "menuName": "만두",
            "tableCount": 1,
            "totalRemainCount": 1,
            "cookList": [
                {
                    "servedCount": 0,
                    "cookId": "ad7eaf2d-be2a-4af3-98b8-33fa53c2364c",
                    "tableNum": 2,
                    "totalCount": 1
                },
                {
                    "servedCount": 3,
                    "cookId": "bd7eaf2d-be2a-4af3-98b8-33fa53c2364c",
                    "tableNum": 2,
                    "totalCount": 5
                }
            ]
        },
        {
            "menuId": "217ba9a3-71e1-401b-8373-471b5aa2b839",
            "menuName": "스테이크",
            "tableCount": 0,
            "totalRemainCount": 0,
            "cookList": []
        }
    ]
}
```
- **Response Failure Example:**
```json
    "success": true,
    "message": "조리중 주문 조회 시 DAO 검색 실패",
    "cookingList": null
```



### 7.Get All Finish Orders
**\- 조리완료 주문 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/finish/all/{date}`
  - `date` : `1`, `2`, `3` 중 하나의 수 (ex. date=1)
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `finishList`: Order (orderId, orderNum, tableNum, userName, phoneNum, totalPrice, menuList)
    - `orderId`: UUID
    - `orderNum` : Integer
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `totalPrice`: Integer
    - `menuList`: Menu (menuName, menuPrice, menuCount)
      - `menuName`: String
      - `menuCount`: Integer
      - `menuPrice`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "message": "조리완료 주문 조회 성공",
    "finishList": [
        {
            "orderId": "8f8afa97-797c-4506-9a46-b9543d554a9b",
            "orderNum": 7,
            "tableNum": 5,
            "userName": "이희연",
            "phoneNum": "01012121212",
            "totalPrice": 11000,
            "menuList": [
                {
                    "menuName": "치즈닭꼬치",
                    "menuPrice": 1000,
                    "menuCount": 4
                },
                {
                    "menuName": "돈까스",
                    "menuPrice": 7000,
                    "menuCount": 1
                }
            ]
        }
    ]
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "message": "조리완료 주문 조회 시 DAO 검색 실패",
    "orderInfo": null
}
```


### 8. Get All Cancel orders
**\- 취소 주문 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/cancel/all/{date}`
  - `date` : `1`, `2`, `3` 중 하나의 수 (ex. date=1)
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `cancelList`: Order (orderId, orderNum, tableNum, userName, phoneNum, totalPrice, menuList)
    - `orderId`: UUID
    - `orderNum` : Integer
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `totalPrice`: Integer
    - `menuList`: Menu (menuName, menuPrice, menuCount)
      - `menuName`: String
      - `menuCount`: Integer
      - `menuPrice`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "cancelList": [
        {
            "orderId": "61996573-9b7b-402c-965f-e119dff7d219",
            "orderNum": 6,
            "tableNum": 5,
            "userName": "이희연",
            "phoneNum": "01012121212",
            "totalPrice": 11000,
            "menuList": [
                {
                    "menuName": "치즈닭꼬치",
                    "menuPrice": 1000,
                    "menuCount": 4
                },
                {
                    "menuName": "돈까스",
                    "menuPrice": 7000,
                    "menuCount": 1
                }
            ]
        }
    ],
    "message": "취소 주문 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "message": "취소 주문 조회 시 DAO 검색 실패",
    "orderInfo": null
}
```


### 9. Get Statistic
**\- 주문 통계 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/statistic/{date}/{type}`
  - `date` : `1`, `2`, `3` 중 하나의 수 (ex. date=1)
  - `type` : `all`, `service`, `normal` 중 하나
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `statistic` : Statistic (totalSale, menuSaleList)
    - `totalSale` : Integer
    - `menuSaleList` : MenuSale (menuCount, menuSale, menuName)
      - `menuName` : String
      - `menuCount` : Integer
      - `menuSale` : Integer
- **Response Success Example:**
```json
{
    "statistic": {
        "totalSale": 7000,
        "menuSaleList": [
            {
                "menuCount": 0,
                "menuSale": 0,
                "menuName": "탕후루"
            },
            {
                "menuCount": 1,
                "menuSale": 7000,
                "menuName": "만두"
            },
            {
                "menuCount": 0,
                "menuSale": 0,
                "menuName": "스테이크"
            },
            {
                "menuCount": 0,
                "menuSale": 0,
                "menuName": "오뎅탕"
            },
            {
                "menuCount": 0,
                "menuSale": 0,
                "menuName": "마라탕"
            },
            {
                "menuCount": 0,
                "menuSale": 0,
                "menuName": "먹태"
            }
        ]
    },
    "success": true,
    "message": "통계 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "statistic": null,
    "success": false,
    "message": "통계 조회 시 DAO 검색 실패"
}
```



### 10. Update Order Cancel
**\- 주문 취소**
- **Endpoint:** `/admin/booth/{boothId}/order/cancel`
- **Method:** `DELETE`
- **Request:** 
  - `orderId`: UUID
- **Request Example:**
```json
{
    "orderId" : "d7fe7f47-09ac-40ff-8df0-82b88462b946"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
- **Response Success Example:**
```json
{
    "success": true,
    "message": "주문 취소 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "message": "주문 취소 시 DAO 검색 실패"
}
```

### 11.Update Order Cancel Restore
**\- 주문 취소 복구**
- **Endpoint:** `/admin/booth/{boothId}/order/cancel/restore`
- **Method:** `PUT`
- **Request:**
  - `orderId` : UUID (unique)
  - `orderType` : String
- **Request Example:**
```json
{
    "orderId" : "15cc11e0-f64b-4b1e-b694-ff76c246dbab",
    "orderType" : "FINISH"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `restoreInfo` : RestoreInfo (orderId, orderType)
    - `orderId` : UUID (unique)
    - `orderType` : String
- **Response Success Example:**
```json
{
    "success": true,
    "restoreInfo": {
        "orderId": "15cc11e0-f64b-4b1e-b694-ff76c246dbab",
        "orderType": "COOKING"
    },
    "message": "주문 취소 복구 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "restoreInfo": null,
    "message": "주문 취소 시 DAO 검색 실패 또는 OrderType 불일치"
}
```

### 12.Update Order isDeposit
**\- 입금 확인**
- **Endpoint:** `/admin/booth/{boothId}/order/deposit`
- **Method:** `PUT`
- **Request:**
  - `orderId` : UUID (unique)
- **Request Example:**
```json
{
    "orderId" : "15cc11e0-f64b-4b1e-b694-ff76c246dbab"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `depositInfo` : DepositInfo (orderId, isDeposit)
    - `orderId` : UUID (unique)
    - `isDeposit` : Boolean
- **Response Success Example:**
```json
{
    "success": true,
    "message": "입금 확인 성공",
    "depositInfo": {
        "orderId": "15cc11e0-f64b-4b1e-b694-ff76c246dbab",
        "isDeposit": true
    }
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "message": "입금 확인 시 DAO 검색 실패 또는 이미 입금 확인된 DAO",
    "depositInfo": null
}
```

### 13.Update Order isDeposit Restore
**\- 입금 확인 복구**
- **Endpoint:** `/admin/booth/{boothId}/order/deposit/restore`
- **Method:** `PUT`
- **Request:**
  - `orderId` : UUID (unique)
- **Request Example:**
```json
{
    "orderId" : "bbd00c30-b64c-4796-b072-2fd67ad94350"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `restoreInfo` : restoreInfo (orderId, isDeposit)
    - `orderId` : UUID (unique)
    - `isDeposit` : Boolean
- **Response Success Example:**
```json
{
    "success": true,
    "restoreInfo": {
        "orderId": "bbd00c30-b64c-4796-b072-2fd67ad94350",
        "isDeposit": false
    },
    "message": "입금 확인 복구 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "restoreInfo": null,
    "message": "입금 확인 복구 시 DAO 검색 실패 또는 이미 입금 대기 상태인 DAO"
}
```

### 14.Update Order isFinish
**\- Order 조리 완료**
- **Endpoint:** `/admin/booth/{boothId}/order/finish`
- **Method:** `PUT`
- **Request:**
  - `orderId` : UUID (unique)
  - `orderType` : String
- **Request Example:**
```json
{
    "orderId" : "15cc11e0-f64b-4b1e-b694-ff76c246dbab",
    "orderType" : "COOKING"
}

```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `finishInfo` : FinishInfo (orderId, orderType)
    - `orderId` : UUID (unique)
    - `orderType` : String
- **Response Success Example:**
```json
{
    "success": true,
    "message": "Order 조리 완료 성공",
    "finishInfo": {
        "orderId": "15cc11e0-f64b-4b1e-b694-ff76c246dbab",
        "orderType": "FINISH"
    }
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "message": "Order 조리 완료 시 DAO 검색 실패 또는 OrderType 불일치",
    "finishInfo": null
}
```

### 15.Update Order isFinish Restore
**\- Order 조리 완료 복구**
- **Endpoint:** `/admin/booth/{boothId}/order/finish/restore`
- **Method:** `PUT`
- **Request:**
  - `orderId` : UUID (unique)
  - `orderType` : String
- **Request Example:**
```json
{
    "orderId" : "15cc11e0-f64b-4b1e-b694-ff76c246dbab",
    "orderType" : "FINISH"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `restoreInfo` : RestoreInfo (orderId, orderType)
    - `orderId` : UUID (unique)
    - `orderType` : String
- **Response Success Example:**
```json
{
    "success": true,
    "restoreInfo": {
        "orderId": "15cc11e0-f64b-4b1e-b694-ff76c246dbab",
        "orderType": "COOKING"
    },
    "message": "Order 조리 완료 복구 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "restoreInfo": null,
    "message": "Order 조리 완료 복구 시 DAO 검색 실패 또는 OrderType 불일치"
}
```

### 16.Update Cook isFinish
**\- Cook 조리 완료**
- **Endpoint:** `/admin/booth/{boothId}/order/cook/finish`
- **Method:** `PUT`
- **Request:**
  - `cookId` : UUID (unique)
- **Request Example:**
```json
{
    "cookId" : "79188d59-e49b-4e29-b999-c3111caf6639"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `finishInfo` : FinishInfo (cookId, isFinish)
    - `cookId` : UUID (unique)
    - `isFinish` : Boolean
- **Response Success Example:**
```json
{
    "success": true,
    "message": "Cook 조리 완료 성공",
    "finishInfo": {
        "cookId": "79188d59-e49b-4e29-b999-c3111caf6639",
        "isFinish": true
    }
}
```
- **Response Failure Example:**
```json
{
    "success": true,
    "message": "Cook 조리 완료 시 DAO 검색 실패",
    "finishInfo": null
}
```

### 17.Update Cook ServedCount
**\- 서빙 수량 변경**
- **Endpoint:** `/admin/booth/{boothId}/order/cook/count`
- **Method:** `PUT`
- **Request:**
  - `cookId` : UUID (unique)
  - `servedCount` : Integer
- **Request Example:**
```json
{
    "cookId" : "ad7eaf2d-be2a-4af3-98b8-33fa53c2364c",
    "servedCount" : 2
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `restoreInfo` : RestoreInfo (cookId, servedCount)
    - `cookId` : UUID (unique)
    - `servedCount` : Integer
- **Response Success Example:**
```json
{
    "success": true,
    "countInfo": {
        "cookId": "ad7eaf2d-be2a-4af3-98b8-33fa53c2364c",
        "servedCount": 2
    },
    "message": "서빙 수량 변경 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "countInfo": null,
    "message": "서빙 수량 변경 시 DAO 검색 실패 또는 부적절한 servedCount 값"
}
```

### 18.Get Date
**\- date(일차 수) 조회**
- **Endpoint:** `/admin/date`
- **Method:** `GET`
- **Request:** None
- **Response:** Integer
- **Response Success Example:**
```json
1
```

### 19.Save Order Service
**\- 서비스 주문 등록**
- **Endpoint:** `/admin/booth/{boothId}/order/service`
- **Method:** `POST`
- **Request:**
  - `tableNum` : Integer
  - `menuInfo` : Menu(menuId, menuName, menuCount, menuPrice)
    - `menuId` : UUID
    - `menuName` : String
    - `menuCount` : Integer
    - `menuPrice` : Integer
  - `totalPrice` : Integer
  - `isCoupon` : Boolean
- **Request Example:**
```json
{
    "tableNum" : 0,
    "menuInfo" : [{"menuId":"23567b96-4239-482c-953a-de26df4613b1","menuName":"무뼈닭발Set","menuCount":1,"menuPrice":18000}],
    "totalPrice" : 18000,
    "isCoupon" : false
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orderId`: UUID
- **Response Success Example:**
```json
{
    "success": true,
    "orderId": "49567b96-4239-482c-953a-de26df4613b1",
    "message": "서비스 주문 등록 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "orderId": "00000000-0000-0000-0000-000000000000",
    "message": "서비스 주문 등록 시 DAO 생성 실패"
}
```

### 20. Get All Table Order
**\- 테이블 별 주문 전체 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/all/table/{tableNum}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `finishList`: Order (orderId, orderType, orderNum, tableNum, userName, phoneNum, totalPrice, isDeposit, menuList, createAt)
    - `orderId`: UUID
    - `orderType` : String
    - `orderNum`: Integer
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `totalPrice`: Integer
    - `isDeposit` : Boolean
    - `menuList`: Menu (menuName, menuPrice, menuCount)
      - `menuName`: String
      - `menuCount`: Integer
      - `menuPrice`: Integer
    - `createAt` : LocalDateTime
- **Response Success Example:**
```json
{
    "orderTableList": [
        {
            "orderId": "b9b418d4-66e7-4acb-b0c0-71c89ecfae54",
            "orderType": "FINISH",
            "orderNum": 174,
            "tableNum": 2,
            "userName": "전준범",
            "phoneNum": "01087168436",
            "totalPrice": 57000,
            "isDeposit": null,
            "menuList": [
                {
                    "menuId": "e9413c19-3405-417c-bb36-8b6bc032d914",
                    "menuName": "강할머니 보쌈",
                    "menuCount": 2,
                    "menuPrice": 30000
                },
                {
                    "menuId": "22888f00-9777-49b0-9299-4e2ec17a7527",
                    "menuName": "갯마을 해물라면",
                    "menuCount": 3,
                    "menuPrice": 18000
                },
               ...
            ],
            "createAt": "2024-09-11T21:57:23.153647"
        },
        {
            "orderId": "d2857ee6-fcaa-4e1c-8063-ca487e43e08b",
            "orderType": "FINISH",
            "orderNum": 179,
            "tableNum": 2,
            "userName": "전준범",
            "phoneNum": "01087168436",
            "totalPrice": 20000,
            "isDeposit": null,
            "menuList": [
                {
                    "menuId": "b84f1649-4550-41d7-b92c-dc2030442efb",
                    "menuName": "보쌈 & 막국수 세트",
                    "menuCount": 1,
                    "menuPrice": 20000
                }
            ],
            "createAt": "2024-09-11T22:01:32.699918"
        },
       ...
    ],
    "success": true,
    "message": "테이블 별 주문 전체 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": false,
    "message": "테이블 별 주문 전체 조회 실패",
    "responseOrderTableAllGetDTOS": null
}
```
