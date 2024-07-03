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
- **Request Example:**
```json
{
    "boothId" : "f7a1d557-8fdd-4173-a635-5735e98514cf",
    "menuName" : "소떡소떡",
    "menuImage" : "사진",
    "menuDescription" : "김김태건",
    "menuPrice" : 5000,
    "isSoldOut" : false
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

### 3. Delete Menu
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