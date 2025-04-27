# API Documentation 
## Endpoints
### 1. Save Menu
**\- 메뉴 등록**

- **Endpoint:** `/admin/menu`
- **Method:** `POST`
- **Request:** 
  - `boothId` : UUID
  - `menuName` : String
  - `menuImage` : String
  - `menuDescription` : String
  - `menuPrice` : Integer
  - `isSoldOut` : Boolean 
  - `isDeleted` : Boolean 
  - `menuType` : MenuType 
  - `menuIndex` : Integer
- **Request Example:**
```json
{
    "boothId" : "bea7a89e-af60-416f-a43f-5f3ee2ba5f61",
    "menuName" : "먹태",
    "menuPrice" : 10000,
    "menuDescription" : "건어물의 끝판왕 먹태",
    "menuImage" : "https://festino/150852b1-1054-4acc-a6b9-2c9db23132fb-muktae.jpeg",
    "menuType" : "MAINMENU",
    "isSoldOut" : false
    "isDeleted" : false
    "menuIndex" : 1
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `menuId` : UUID (unique)
- **Response Example:**
- Response Success Example
```json
{
    "success": true,
    "message": "메뉴 저장 성공",
    "menuId": "c17f219d-a86c-4c08-8c9a-76b2d2ac5c00"
}
```
- Response Failure Example
```json
{
    "success": false,
    "message": "메뉴 저장 시 DAO 등록 실패",
    "menuId": null
}
```


### 2. Update Menu
**\- 메뉴 수정**

- **Endpoint:** `/admin/menu`
- **Method:** `PUT`
- **Request:** 
  - `menuId` : UUID
  - `boothId` : UUID
  - `menuName` : String
  - `menuImage` : String
  - `menuDescription` : String
  - `menuPrice` : Integer
  - `isSoldOut` : Boolean 
  - `menuType` : MenuType 
  - `menuIndex` : Integer
- **Request Example:**
```json
{
    "menuId" : "c17f219d-a86c-4c08-8c9a-76b2d2ac5c00",
    "boothId" : "bea7a89e-af60-416f-a43f-5f3ee2ba5f61",
    "menuName" : "먹태",
    "menuPrice" : 10000,
    "menuDescription" : "건어물의 끝판왕 먹태",
    "menuImage" : "https://festino/150852b1-1054-4acc-a6b9-2c9db23132fb-muktae.jpeg",
    "menuType" : "MAINMENU",
    "isSoldOut" : false
    "menuIndex" : 2
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `menuId` : UUID (unique)
- **Response Example:**
- Response Success Example
```json
{
    "success": true,
    "menuId": "c17f219d-a86c-4c08-8c9a-76b2d2ac5c00",
    "message": "메뉴 수정 성공"
}
```
- Response Failure Example
```json
{
    "success": false,
    "message": "메뉴 수정 시 DAO 등록 실패",
    "menuId": null
}
```

### 3. Update Menu SoldOut
**\- 메뉴 품절여부 수정**

- **Endpoint:** `/admin/menu/sold-out`
- **Method:** `PUT`
- **Request:** 
  - `menuId` : UUID
  - `boothId` : UUID
  - `isSoldOut` : Boolean 
- **Request Example:**
```json
{
    "menuId" : "c17f219d-a86c-4c08-8c9a-76b2d2ac5c00",
    "boothId" : "bea7a89e-af60-416f-a43f-5f3ee2ba5f61",
    "isSoldOut" : true
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `soldOutInfo` (menuId, isSoldOut)
    - `menuId` : UUID
    - `isSoldOut` : Boolean
- **Response Example:**
- Response Success Example
```json
{
    "success": true,
    "soldOutInfo": {
        "menuId": "c17f219d-a86c-4c08-8c9a-76b2d2ac5c00",
        "isSoldOut": false
    },
    "message": "메뉴 품절여부 수정 성공"
}
```
- Response Failure Example
```json
{
    "success": false,
    "message": "메뉴 품절여부 수정 시 DAO 등록 실패",
    "menuId": null
}
```


### 4. Delete Menu
**\- 메뉴 삭제**

- **Endpoint:** `/admin/menu`
- **Method:** `Delete`
- **Request:** 
  - `menuId` : UUID
  - `boothId` : UUID
- **Request Example:**
```json
{
    "menuId" : "c17f219d-a86c-4c08-8c9a-76b2d2ac5c00",
    "boothId" : "bea7a89e-af60-416f-a43f-5f3ee2ba5f61"
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `menuId` : UUID
- **Response Example:**
- Response Success Example
```json
{
    "success": true,
    "message": "메뉴 삭제 성공",
    "menuId" : "c17f219d-a86c-4c08-8c9a-76b2d2ac5c00",
}
```
- Response Failure Example
```json
{
    "success": false,
    "message": "메뉴 삭제 시 DAO 검색 실패",
}
```


### 5. Get Menu
**\- 메뉴 조회**

- **Endpoint:** `/admin/menu/{menuId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `menuInfo` : Menu(menuId, menuName, menuPrice, menuDescription, menuImage, isSoldOut, menuType)
      - `menuId`: UUID (unique)
      - `menuName`: String
      - `menuPrice`: Integer
      - `menuDescription`: String
      - `menuImage`: String
      - `isSoldOut`: Boolean
      - `menuType`: String
- **Response Example:**
- Response Success Example
```json
{
    "menuInfo": {
        "menuId": "c17f219d-a86c-4c08-8c9a-76b2d2ac5c00",
        "menuName": "먹태",
        "menuImage": "https://festino/150852b1-1054-4acc-a6b9-2c9db23132fb-muktae.jpeg",
        "menuDescription": "건어물의 끝판왕 먹태",
        "menuPrice": 10000,
        "isSoldOut": false,
        "menuType": "MAINMENU"
    },
    "success": true,
    "message": "메뉴 조회 성공"
}
```
- Response Failure Example
```json
{
    "menuInfo": null,
    "success": false,
    "message": "메뉴 조회 시 DAO 검색 실패"
}
```

### 6. Get Menu All
**\- 메뉴 카테고리 별 전체 조회**

- **Endpoint:** `/admin/menu/all/booth/{boothId}?menuType=`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `menus` : Menu(menuId, menuName, menuPrice, menuDescription, menuImage, isSoldOut, menuType)
      - `menuId`: UUID (unique)
      - `menuName`: String
      - `menuPrice`: Integer
      - `menuDescription`: String
      - `menuImage`: String
      - `isSoldOut`: Boolean
      - `menuType`: String
- **Response Example:**
- Response Success Example
```json
{
    "success": true,
    "menuList": [
        {
            "menuId": "b3b7d82a-3f2f-42f1-8ca3-0fbc9d18284d",
            "menuName": "오뎅탕",
            "menuImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/c17b2bd5-3dcc-42ec-b5a0-27e589f59a8c-fishCakeSoup.jpeg",
            "menuDescription": "탕탕 후루후루의 뒤를 이을 오뎅탕",
            "menuPrice": 12000,
            "isSoldOut": false,
            "menuType": "MAINMENU"
        },
        {
            "menuId": "db86e572-6d69-4440-90cc-16075268cb35",
            "menuName": "탕후루",
            "menuImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/6724a695-d84e-4725-a89e-2e549e7c613d-tanghulu.jpeg",
            "menuDescription": "선배 혹시 탕후루도 같이?",
            "menuPrice": 4000,
            "isSoldOut": true,
            "menuType": "MAINMENU"
        },
       "..."
    ],
    "message": "메뉴 전체조회 성공"
}
```
- Response Failure Example
```json
{
    "menuList": null,
    "success": false,
    "message": "메뉴 전체조회 DAO 검색 실패"
}
```