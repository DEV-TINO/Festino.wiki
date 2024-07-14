# API Documentation

## Endpoints

### 1. Get Day Booth
**\- 주간 부스 디테일 조회**

- **EndPoint:** `/main/booth/day/{boothId}`
- **Method:** `GET`
- **Request:** 
  - `boothId`: UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `boothId`: UUID
  - `boothName`: String
  - `adminCategory` : String
  - `adminName` : String
  - `openTime` : String
  - `closeTime` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `location` : String
  - `isOpen` : Boolean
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
### 2. Get Night Booth
**\- 야간 부스 디테일 조회**

- **EndPoint:** `/main/booth/night/{boothId}`
- **Method:** `GET`
- **Request:** 
  - `boothId`: UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `boothId`: UUID
  - `boothName`: String
  - `adminCategory` : String
  - `adminName` : String
  - `openTime` : String
  - `closeTime` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `location` : String
  - `isOpen` : Boolean
  - `isOrder` : Boolean
  - `isReservation` : Boolean
  - `totalReservationNum` : Integer
  - `menuList`: Menu (menuId, menuName, menuDescription, menuImage, menuPrice, isSoldOut)
    - `menuId`: UUID
    - `menuName`: String
    - `menuDescription`: String
    - `menuImage`: String
    - `menuPrice`: String
    - `isSoldOut`: Boolean
- **Response Success Example:**
```json
{
    "success" : true,
    "message" : "야간 부스 저장 성공",
    "boothInfo": {
        "boothId" : "d73c93e5-a7c3-490c-b558-5a9423d848e9",
        "boothName" : "소공 화이팅",
        "adminCategory" : "야간 부스",
        "adminName" : "소공 회장",
        "openTime" : "17:00",
        "closeTime" : "24:00",
        "boothIntro" : "코딩 하는 동아리입니다.",
        "boothImage" : "sdkljfl",
        "location" : "jilsdfjlks",
        "isOpen" : true,
        "isOrder" : true,
        "isReservation" : true,
        "totalReservationNum" : 3,
        "menuInfo" : [
            {
                "menuId" : "cb2a2f3b-4aaf-4d63-8195-2576fd2ebf47",
                "menuName": "닭꼬치",
                "menuDescription": "닭꼬치 맛있겠따",
                "menuImage": "image.png",
                "menuPrice": 1000,
                "isSoldOut": true
            },
            {
                "menuId" : "cb2a2f3b-4aaf-4d63-8195-2576fd2ebf47",
                "menuName": "닭꼬치",
                "menuDescription": "닭꼬치 맛있겠따",
                "menuImage": "image.png",
                "menuPrice": 1000,
                "isSoldOut": true
            },
           "..."
        ]
    }
}

```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "야간 부스 저장 시 DAO 저장 실패",
    "boothInfo": null
}
```
### 3. Get Food Booth
**\- 푸드트럭 부스 디테일 조회**
- **EndPoint:** `/main/booth/food/{boothId}`
- **Method:** `GET`
- **Request:** 
  - `boothId`: UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `boothId`: UUID
  - `boothName`: String
  - `adminCategory` : String
  - `adminName` : String
  - `openTime` : String
  - `closeTime` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `location` : String
  - `isOpen` : Boolean
- **Response Success Example:**
```json
{
    "success" : true,
    "message" : "푸드트럭 부스 저장 성공",
    "boothInfo": {
        "boothId" : "d73c93e5-a7c3-490c-b558-5a9423d848e9",
        "boothName" : "타코야끼 화이팅",
        "adminCategory" : "푸드트럭 부스",
        "adminName" : "유수현 바보",
        "openTime" : "10:00",
        "closeTime" : "20:00",
        "boothIntro" : "타코야끼 먹고싶다",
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
    "message" : "푸드트럭 부스 저장 시 DAO 저장 실패",
    "boothInfo": null
}
```
### 4. Get All Booth
**\- 부스 전체 조회**
- **EndPoint:** `/main/booth/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `boothId`: UUID
  - `boothName`: String
  - `adminCategory`: String
  - `adminName`: String
  - `openTime`: String
  - `closeTime`: String
  - `boothIntro`: String
  - `boothImage`: String
  - `location`: String
  - `isOpen`: Boolean
- **Response Success Example:**
```json
{
    "boothInfo": {
        "nightBoothInfo": [
            {
                "boothId": "3a44d49f-44c0-4939-b7e8-440544eb47b2",
                "boothName": "소공 화이팅",
                "adminCategory": "야간부스",
                "adminName": "소공",
                "openTime": "01:00",
                "closeTime": "12:00",
                "boothIntro": "등록?",
                "boothImage": "Image",
                "location": "123",
                "isOpen": false
            },
            {
                "boothId": "4f1f0d0a-001b-4ff0-aea4-9728742f968f",
                "boothName": "디자인 화이팅",
                "adminCategory": "야간부스",
                "adminName": "디자인",
                "openTime": "01:00",
                "closeTime": "12:00",
                "boothIntro": "수정",
                "boothImage": "Image",
                "location": "123",
                "isOpen": false
            },
           "..."
        ],
        "dayBoothInfo": [
            {
                "boothId": "688a5672-b7be-427f-b33c-8356ced9955b",
                "boothName": "컴공 화이팅",
                "adminCategory": "주간부스",
                "adminName": "컴공",
                "openTime": "08:00",
                "closeTime": "14:00",
                "boothIntro": "하이",
                "boothImage": "Image",
                "location": "123",
                "isOpen": false
            },
            {
                "boothId": "ad7bf1ab-5079-46b3-9aac-aca5182c4ab6",
                "boothName": "컴공 화이팅",
                "adminCategory": "주간부스",
                "adminName": "컴공",
                "openTime": "08:00",
                "closeTime": "14:00",
                "boothIntro": "하이",
                "boothImage": "Image",
                "location": "123",
                "isOpen": false
            },
           "..."
        ],
        "foodBoothInfo": [
            {
                "boothId": "da67edbc-9ea4-4001-b773-22449484a59a",
                "boothName": "김태건 바보",
                "adminCategory": "푸드트럭",
                "adminName": "김태건",
                "openTime": "01:00",
                "closeTime": "02:00",
                "boothIntro": "하이",
                "boothImage": "Image",
                "location": "123",
                "isOpen": false
            },
            {
                "boothId": "0f884b9c-8c7c-459b-abc5-2416b047c77d",
                "boothName": "김태건 바보",
                "adminCategory": "푸드트럭",
                "adminName": "김태건",
                "openTime": "01:00",
                "closeTime": "02:00",
                "boothIntro": "하이",
                "boothImage": "Image",
                "location": "123",
                "isOpen": false
            },
           "..."
        ]
    },
    "success": true,
    "message": "전체 부스 저장 성공"
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "부스 저장 시 DAO 저장 실패",
    "boothInfo": null
}
```