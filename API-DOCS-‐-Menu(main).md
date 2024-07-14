# API Documentation

## Endpoints

### 1. Get Menus
**\- 부스 별 전체 메뉴 조회**

- **EndPoint:** `/main/menu/all/booth/{boothId}`
- **Method:** `GET`
- **Request:** 
  - `boothId`: UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `menuId`: UUID
  - `menuName`: String
  - `menuDescription` : String
  - `menuImage` : String
  - `menuPrice` : Integer
  - `isSoldOut` : Boolean
- **Response Success Example:**
```json
{
    "success" : true,
    "message" : "주간 부스 저장 성공",
    "boothInfo": {
        "boothId" : "d73c93e5-a7c3-490c-b558-5a9423d848e9",
        "boothName" : "산탁구 화이팅",
        "adminCategory" : "주간 부스",
        "adminName" : "산탁구 회장",
        "openTime" : "10:00",
        "closeTime" : "17:00",
        "boothIntro" : "탁구 치는 동아리입니다.",
        "boothImage" : "sdkljfl",
        "location" : "jilsdfjlks",
        "isOpen" : true
    }
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "주간 부스 저장 시 DAO 저장 실패",
    "boothInfo": null
}
```