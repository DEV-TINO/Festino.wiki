# API Documentation

## Endpoints

### 1. Get Day Booth
**\- 주간 부스 디테일 조회**

- **EndPoint:** `/main/booth/day/{boothId}`
- **Method:** `GET`
- **Request:** None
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
- **Request:** None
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
  - `menuInfo` : [
{
    `main` : [String],
    `sub` : [String]
  }
]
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
                "main" : ["매콤닭꼬치"],
                "sub" : ["추억의 달고나"]
            }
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
- **Request:** None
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
                "boothId": "ad7bf1ab-5079-46b3-9aac-aca5182c4ab6",
                "boothName": "컴공 화이팅",
                "adminCategory": "야간부스",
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
                "adminCategory": "야간부스",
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
        "dayBoothInfo": [
            {
                "boothId": "ad7bf1ab-5079-46b3-9aac-aca5182c4ab6",
                "boothName": "산탁구 화이팅",
                "adminCategory": "주간부스",
                "adminName": "산탁구",
                "openTime": "08:00",
                "closeTime": "14:00",
                "boothIntro": "하이",
                "boothImage": "Image",
                "location": "123",
                "isOpen": false
            },
            {
                "boothId": "ad7bf1ab-5079-46b3-9aac-aca5182c4ab6",
                "boothName": "간지 화이팅",
                "adminCategory": "주간부스",
                "adminName": "간지",
                "openTime": "08:00",
                "closeTime": "14:00",
                "boothIntro": "하이",
                "boothImage": "Image",
                "location": "123",
                "isOpen": false
            },
            "..."
        ],
        "foodBoothList": [
            {
                "boothId": "688a5672-b7be-427f-b33c-8356ced9955b",
                "boothName": "타코야끼 화이팅",
                "adminCategory": "주간부스",
                "adminName": "문어",
                "openTime": "08:00",
                "closeTime": "14:00",
                "boothIntro": "하이",
                "boothImage": "Image",
                "location": "123",
                "isOpen": false
            },
            {
                "boothId": "ad7bf1ab-5079-46b3-9aac-aca5182c4ab6",
                "boothName": "카페 화이팅",
                "adminCategory": "주간부스",
                "adminName": "원두",
                "openTime": "08:00",
                "closeTime": "14:00",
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