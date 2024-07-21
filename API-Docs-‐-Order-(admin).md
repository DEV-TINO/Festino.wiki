# API Documentation

## Endpoints

### 1.Get All Table Orders
**\- 테이블 주문 현황 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/table/{date}`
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
**\- 전체 주문조회**
- **Endpoint:** `/admin/booth/{boothId}/order/all/{date}`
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

### 4.Get Waiting-deposit Orders
**\- 입금대기 주문조회**
- **Endpoint:** `/admin/booth/{boothId}/order/deposit/all/{date}`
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
        },
        ...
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

### 5.Get Finished Orders
**\- 조리완료 주문조회**
- **Endpoint:** `/admin/booth/{boothId}/order/finish/all/{date}`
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

### 6. Get Cancel orders
**\- 취소 주문 조회**
- **Endpoint:** `/admin/booth/{boothId}/order/cancel/all/{date}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orderList`: Order (orderId, orderNum, tableNum, userName, phoneNum, totalPrice, menuInfo)
    - `orderId`: UUID
    - `orderNum` : Integer
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `totalPrice`: Integer
    - `menuInfo`: Menu (menuId, menuName, menuPrice, menuCount)
      - `menuId`: UUID
      - `menuName`: String
      - `menuCount`: Integer
      - `menuPrice`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "orderList": [
        {
            "orderId": "a1d3aa32-5272-45b3-ace2-dcd0e48f280b",
            "orderNum": null,
            "tableNum": 0,
            "userName": "zz",
            "phoneNum": "12121212121",
            "totalPrice": 10000000,
            "menuInfo": [
                {
                    "menuId": "24838041-5501-423b-8bce-f1b93e959829",
                    "menuName": "유수현2",
                    "menuCount": 1,
                    "menuPrice": 10000000
                }
            ]
        },
        {
            "orderId": "59ba06cb-7052-4dd5-b692-54bded5662af",
            "orderNum": null,
            "tableNum": 0,
            "userName": "ddd",
            "phoneNum": "12312312312",
            "totalPrice": 20000000,
            "menuInfo": [
                {
                    "menuId": "24838041-5501-423b-8bce-f1b93e959829",
                    "menuName": "유수현2",
                    "menuCount": 2,
                    "menuPrice": 10000000
                }
            ]
        },
       "..."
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

### 7. Delete order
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

### 8.Update Cancel Order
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

### 9.Update isDeposit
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
    "message": "입금 확인 시 DAO 검색 실패",
    "depositInfo": null
}
```

### 10.Update Order Finished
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

### 11.Restore Order Finished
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

### 12.Update Cook isEnd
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

### 13.Update Served Count
**\- 서빙 수량 변경**
- **Endpoint:** `/admin/booth/{boothId}/order/cook/count`
- **Method:** `PUT`
- **Request:**
  - `cookId` : UUID (unique)
  - `servedCount` : Integer
- **Request Example:**
```json
{
    "cookId" : "79188d59-e49b-4e29-b999-c3111caf6639",
    "servedCount" : 0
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
    "restoreInfo": {
        "cookId": "79188d59-e49b-4e29-b999-c3111caf6639",
        "servedCount": 0
    },
    "message": "서빙 수량 변경 성공"
}
```
- **Response Failure Example:**
```json
{
    "success": true,
    "restoreInfo": null,
    "message": "서빙 수량 변경 성공"
}
```
