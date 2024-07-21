# API Documentation

## Endpoints

### 1.Get All Simple Orders
**\- 테이블 주문 현황**
- **Endpoint:** `/admin/booth/{boothId}/order/table`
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
    "message": "테이블 주문 현황 조회 성공",
    "orderList": [
        {
            "orderId": "8f8afa97-797c-4506-9a46-b9543d554a9b",
            "orderType": "COOKING",
            "tableNum": 5,
            "servedCount": 0,
            "totalCount": 0
        },
        {
            "orderId": "f9904d9c-4d28-4f4d-b156-3ef1b8b3ed78",
            "orderType": "COOKING",
            "tableNum": 5,
            "servedCount": 0,
            "totalCount": 0
        },
       "..."
    ]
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

### 2.Get Order Detail
**\- 주문내역 상세보기**
- **Endpoint:** `/admin/booth/{boothId}/order/{order}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orderInfo` Order (orderId, orderNum, tableNum, userName, phoneNum, totalPrice, menuInfo)
    - `orderId`: UUID
    - `orderNum` : Integer
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `totalPrice`: Integer
    - `menuInfo`: Menu (menuName, menuPrice, menuCount)
      - `menuName`: String
      - `menuCount`: Integer
      - `menuPrice`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "orderInfo": {
        "orderId": "f9904d9c-4d28-4f4d-b156-3ef1b8b3ed78",
        "orderNum": 3,
        "tableNum": 5,
        "userName": "이희연",
        "phoneNum": "01012121212",
        "totalPrice": 11000,
        "menuInfo": [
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
- **Endpoint:** `/admin/booth/{boothId}/order/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orderList`: Order (orderId, orderType, orderNum, tableNum, userName, phoneNum, totalPrice, menuInfo)
    - `orderId`: UUID
    - `orderType` : String
    - `orderNum` : Integer
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `totalPrice`: Integer
    - `menuInfo`: Menu (menuName, menuPrice, menuCount)
      - `menuName`: String
      - `menuCount`: Integer
      - `menuPrice`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "orderList": [
        {
            "orderId": "0983a813-b23b-4662-93e8-d7db4eaffacf",
            "orderType": "WAIT_DEPOSIT",
            "orderNum": 13,
            "tableNum": 5,
            "userName": "이희연",
            "phoneNum": "01012121212",
            "totalPrice": 11000,
            "menuInfo": [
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
            "orderId": "8f8afa97-797c-4506-9a46-b9543d554a9b",
            "orderType": "COOKING",
            "orderNum": 7,
            "tableNum": 5,
            "userName": "이희연",
            "phoneNum": "01012121212",
            "totalPrice": 11000,
            "menuInfo": [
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
       "..."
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
- **Endpoint:** `/admin/booth/{boothId}/order`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orderList`: Order (orderId, orderNum, tableNum, userName, phoneNum, menuInfo)
    - `orderId`: UUID
    - `orderNum` : Integer
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `totalPrice`: Integer
    - `menuInfo`: Menu (menuName, menuPrice, menuCount)
      - `menuName`: String
      - `menuCount`: Integer
      - `menuPrice`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "orderList": [
        {
            "orderId": "0983a813-b23b-4662-93e8-d7db4eaffacf",
            "orderType": "WAIT_DEPOSIT",
            "orderNum": 13,
            "tableNum": 5,
            "userName": "이희연",
            "phoneNum": "01012121212",
            "totalPrice": 11000,
            "menuInfo": [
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
            "orderId": "8f8afa97-797c-4506-9a46-b9543d554a9b",
            "orderType": "COOKING",
            "orderNum": 7,
            "tableNum": 5,
            "userName": "이희연",
            "phoneNum": "01012121212",
            "totalPrice": 11000,
            "menuInfo": [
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
       "..."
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
- **Endpoint:** `/admin/booth/{boothId}/order`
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
    "orders": [
        {
            "orderId": "a4903f6a-4fcc-4ef1-9fa0-79d95e0504a2",
            "orderNum": null,
            "tableNum": 0,
            "userName": "ㅋㅋ",
            "phoneNum": "23231321312",
            "totalPrice": 44000,
            "menuInfo": [
                {
                    "menuId": "3134ebc5-338c-416e-a68f-ef64a7282f0c",
                    "menuName": "스테이크",
                    "menuCount": 2,
                    "menuPrice": 15000
                },
                {
                    "menuId": "18fe7b3c-8913-49b3-b63f-9cdc130b96f9",
                    "menuName": "만두",
                    "menuCount": 2,
                    "menuPrice": 7000
                }
            ]
        },
        {
            "orderId": "f2542f2e-8e39-46a9-a277-109263ec84e3",
            "orderNum": null,
            "tableNum": 0,
            "userName": "dd",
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
       "..."
    ],
    "message": "조리완료 주문 조회 성공"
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
- **Endpoint:** `/admin/booth/{boothId}/order/cancel/all`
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
