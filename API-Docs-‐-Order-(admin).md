# API Documentation

## Endpoints

### 1.Get All Simple Orders
**\- 테이블 주문 현황**
- **Endpoint:** `/admin/booth/{boothId}/order`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orders`: Order (orderId, orderType, tableNum, servedCount, totalCount)
    - `orderId`: UUID
    - `orderType` : String
    - `tableNum`: Integer
    - `servedCount`: Integer
    - `totalCount`: Integer
- **Response Success Example:**
```json
{
    "success" : true,
    "message" : "테이블 주문 현황 조회 성공",
    "orders" : [
        {
            "orderId" : "30905ac5-91ae-47c8-ab10-287f684111c4",
            "tableNum" : 5,
            "servedCount" : 4,
            "totalCount" : 7
        },
        {
            "orderId" : "30905ac5-91ae-47c8-ab10-287f684111c4",
            "tableNum" : 5,
            "servedCount" : 8,
            "totalCount" : 10
        }
    ]
}
```

### 2.Get Order Detail
**\- 주문내역 상세보기**
- **Endpoint:** `/admin/booth/{boothId}/order/detail`
- **Method:** `GET`
- **Request:**
  - `orderId`: UUID (unique)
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
    "success" : true,
    "message" : "주문내역 상세보기 조회 성공",
    "orderInfo" : {
        "orderId" : "30905ac5-91ae-47c8-ab10-287f684111c4",
        "orderNum" : 78,
        "tableNum" : 5,
        "userName" : "김예린",
        "phoneNum" : "010-1234-5678",
        "totalPrice" : 21000,
        "menuInfo" : [
            {
                "menuName" : "치즈닭꼬치",
                "menuCount" : 3,
                "menuPrice" : 12000
            },
            {
                "menuName" : "콘치즈",
                "menuCount" : 1,
                "menuPrice" : 9000
            }             
        ]
    }
}
```

### 3.Get All Orders
**\- 전체 주문조회**
- **Endpoint:** `/admin/booth/{boothId}/order`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orders`: Order (orderId, orderType, orderNum, tableNum, userName, phoneNum, menuInfo)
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

### 4.Get Waiting-deposit Orders
**\- 입금대기 주문조회**
- **Endpoint:** `/admin/booth/{boothId}/order`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orders`: Order (orderId, orderNum, tableNum, userName, phoneNum, menuInfo)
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

### 5.Get Cooking Orders
**\- 조리중 주문조회**
- **Endpoint:** `/admin/booth/{boothId}/order`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `menus` : Menu (menuName, tableCount, totalRemainCount, cooks)
    - `menuName` : String
    - `tableCount` : Integer
    - `totalRemainCount` : Integer
    - `cooks` : Cook (cookId, tableNum, totalCount, servedCount)
      - `cookId` : UUID (unique)
      - `tableNum` : Integer
      - `totalCount` : Integer
      - `servedCount` : Integer

### 6.Get Finished Orders
**\- 조리완료 주문조회**
- **Endpoint:** `/admin/booth/{boothId}/order`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orders`: Order (orderId, orderNum, tableNum, userName, phoneNum, menuInfo)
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

### 7.Get Real-time Orders
**\- 실시간 주문조회**
- **Endpoint:** `/admin/booth/{boothId}/order`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `realTImeInfo` : RealTimeInfo(waitDepositOrders, cookingMenus, finishedOrders)
    - `waitDepositOrders` : Order (orderId, orderNum, tableNum, userName, phoneNum, menuInfo)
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
    - `cookingMenus` : Menu (menuName, tableCount, totalRemainCount, cooks)
      - `menuName` : String
      - `tableCount` : Integer
      - `totalRemainCount` : Integer
      - `cooks` : Cook (cookId, tableNum, totalCount, servedCount)
        - `cookId` : UUID (unique)
        - `tableNum` : Integer
        - `totalCount` : Integer
        - `servedCount` : Integer
    - `finishedOrders` : Order (orderId, orderNum, tableNum, userName, phoneNum, menuInfo)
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

### 8.Update isDeposit
**\- 입금 확인**
- **Endpoint:** `/admin/booth/{boothId}/order`
- **Method:** `PUT`
- **Request:**
  - `orderId` : UUID (unique)
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `depositInfo` : DepositInfo (orderId, isDeposit)
    - `orderId` : UUID (unique)
    - `isDeposit` : Boolean

### 9.Update Cook isEnd
**\- Cook 조리 완료**
- **Endpoint:** `/admin/booth/{boothId}/order`
- **Method:** `PUT`
- **Request:**
  - `cookId` : UUID (unique)
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `endInfo` : EndInfo (cookId, isEnd)
    - `cookId` : UUID (unique)
    - `isEnd` : Boolean

### 10.Update Order Finished
**\- Order 조리 완료**
- **Endpoint:** `/admin/booth/{boothId}/order`
- **Method:** `PUT`
- **Request:**
  - `orderId` : UUID (unique)
  - `orderType` : String
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `orderTypeInfo` : OrderTypeInfo (orderId, orderType)
    - `orderId` : UUID (unique)
    - `orderType` : String