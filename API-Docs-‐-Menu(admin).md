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
    "menuId": "f7a1d557-8fdd-4173-a635-5735e98514cf"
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