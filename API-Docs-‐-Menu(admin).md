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
  - `menuType` : MenuType 
- **Request Example:**
```json
{
    "boothId" : "f7a1d557-8fdd-4173-a635-5735e98514cf",
    "menuName" : "소떡소떡",
    "menuImage" : "사진",
    "menuDescription" : "김김태건바부",
    "menuPrice" : 5000,
    "isSoldOut" : false
    "menuType" : "MAINMENU"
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
    "menuId": "a7a1d557-8fdd-4173-a635-5735e98514cf"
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
- **Request Example:**
```json
{
    "menuId" : "a7a1d557-8fdd-4173-a635-5735e98514cf",
    "boothId" : "f7a1d557-8fdd-4173-a635-5735e98514cf",
    "menuName" : "치킨",
    "menuImage" : "사진",
    "menuDescription" : "김김태태건건",
    "menuPrice" : 10000,
    "isSoldOut" : true
    "menuType" : "SUBMENU"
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
    "message": "메뉴 수정 성공",
    "menuId": "a7a1d557-8fdd-4173-a635-5735e98514cf"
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
    "menuId" : "cb2a2f3b-4aaf-4d63-8195-2576fd2ebf47",
    "boothId" : "f7a1d557-8fdd-4173-a635-5735e98514cf",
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
    "message": "메뉴 품절여부 수정 성공",
    "soldOutInfo": {
        "menuId": "cb2a2f3b-4aaf-4d63-8195-2576fd2ebf47",
        "isSoldOut": false
    },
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
    "menuId" : "a7a1d557-8fdd-4173-a635-5735e98514cf",
    "boothId" : "f7a1d557-8fdd-4173-a635-5735e98514cf",
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
- **Response Example:**
- Response Success Example
```json
{
    "success": true,
    "message": "메뉴 삭제 성공",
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
 	   "menuId": "ez8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
 	   "menuName" : "소떡소떡",
 	   "menuPrice" : 7000,
 	   "menuDescription" : "이건 김태건소떡",
 	   "menuImage" : "사진",
 	   "isSoldOut" : true
 	   "menuType" : "MAINMENU"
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
**\- 메뉴 전체 조회**

- **Endpoint:** `/admin/menu/all/booth/{boothId}`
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
    "menus": [
        {
            "menuId": "cb2a2f3b-4aaf-4d63-8195-2576fd2ebf47",
            "menuName": "소떡소떡",
            "menuImage": "사진1",
            "menuDescription": "이건 맛있다!",
            "menuPrice": 7000,
            "isSoldOut": true
            "menuType": "MAINMENU"
        },
        {
            "menuId": "32f6158e-38fb-4cdf-9cd4-39f870e125d2",
            "menuName": "피자",
            "menuImage": "사진2",
            "menuDescription": "피자 먹고싶다",
            "menuPrice": 20000,
            "isSoldOut": false
            "menuType": "SUBMENU"
        },
        {
            "menuId": "d7cdc29e-46e0-4c11-ab05-55ffa2f5c604",
            "menuName": "육회",
            "menuImage": "사진3",
            "menuDescription": "육회가 진짜 맛있는데,,",
            "menuPrice": 15000,
            "isSoldOut": true
            "menuType": "MAINMENU"
        }
        "..."
    ],
    "success": true,
    "message": "메뉴 전체조회 성공"
}
```
- Response Failure Example
```json
{
    "menus": null,
    "success": false,
    "message": "메뉴 전체조회 DAO 검색 실패"
}
```