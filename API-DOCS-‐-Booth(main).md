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
  - `boothInfo` (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, markerNum, location, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: List<String>
      - `markerNum`: Integer
      - `location`: String
      - `isOpen`: Boolean
- **Response Success Example:**
```json
{
    "boothInfo": {
        "boothId": "d7135dc9-b9ed-48f2-9d35-5cea3ac8885b",
        "boothName": "FEEL so good!!",
        "adminCategory": "주간부스",
        "adminName": "FEEL",
        "openTime": "12:00",
        "closeTime": "18:00",
        "boothIntro": "한국공학대학교 중앙밴드동아리 FEEL입니다.",
        "boothImage": [
            "https://festino/7ea1d4e0-ae96-4044-b4b0-c830eeaeece3-feal.jpg",
            "https://festino/b2be3e8c-d7f8-4a1a-abdf-574700b27ff3-feal-dayBooth.jpeg"
        ],
        "markerNum": 25
        "location": "D동 앞",
        "isOpen": true
    },
    "success": true,
    "message": "주간 부스 저장 성공"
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
  - `boothInfo` (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, location, isOpen, isOrder, isReservation, totalReservationNum, markerNum)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: List<String>
      - `location`: String
      - `isOpen`: Boolean
      - `isOrder` : Boolean
      - `isReservation` : Boolean
      - `totalReservationNum` : Integer
      - `markerNum` : Integer
      - `menuList`: Menu (menuId, menuName, menuDescription, menuImage, menuPrice, isSoldOut)
          - `menuId`: UUID
          - `menuName`: String
          - `menuDescription`: String
          - `menuImage`: String
          - `menuPrice`: String
          - `isSoldOut`: Boolean
      - `accountInfo`: Account (account, accountHolder, bankName)
          - `account`: String
          - `accountHolder`: String
          - `bankName`: String
- **Response Success Example:**
```json
{
    "boothInfo": {
        "boothId": "4c0fdc4d-4a3d-4ba7-acc3-0d5d46d7f6f1",
        "boothName": "MECA : 메이드 카페",
        "adminCategory": "야간부스",
        "adminName": "메카트로닉스공학과",
        "openTime": "18:00",
        "closeTime": "24:00",
        "boothIntro": "한국공학대학교 제25대 메카트로닉스공학부 학생회 Drawing",
        "boothImage": [
            "https://festino/ba46faf0-bd78-4a78-a68b-3980304dc45e-mecatronic-nightBooth.jpg",
            "https://festino/ddb4957b-3a67-46e0-9e34-5a1e6b10fbe6-mecatronic-nightBooth2.jpg"
        ],
        "location": "운동장",
        "accountInfo": {
            "account": "123456789",
            "accountHolder": "이승민",
            "bankName": "신한"
        },
        "isOpen": true,
        "isOrder": true,
        "isReservation": true,
        "totalReservationNum": 7,
        "markerNum": 12
        "menuList": [
            {
                "menuId": "ba4baffc-16bc-4642-aff4-0c1b0c9300ab",
                "menuName": "탕후루",
                "menuDescription": "선배 혹시 탕후루도 같이?",
                "menuImage": "https://festino/6724a695-d84e-4725-a89e-2e549e7c613d-tanghulu.jpeg",
                "menuPrice": 4000,
                "isSoldOut": false,
                "menuType": 0
            },
            {
                "menuId": "0cc2e165-503e-4fed-aa60-44c9d9d2ea1d",
                "menuName": "먹태",
                "menuDescription": "건어물의 끝판왕 먹태",
                "menuImage": "https://festino/150852b1-1054-4acc-a6b9-2c9db23132fb-muktae.jpeg",
                "menuPrice": 10000,
                "isSoldOut": false,
                "menuType": 1
            },
           "..."
        ]
    },
    "success": true,
    "message": "야간 부스 저장 성공"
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
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothInfo` (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, markerNum, location, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: List<String>
      - `markerNum`: Integer
      - `location`: String
      - `isOpen`: Boolean
- **Response Success Example:**
```json
{
    "boothInfo": {
        "boothId": "3f5ce05c-ea9a-4070-a389-1e155c5e55dd",
        "boothName": "조각 스테이크",
        "adminCategory": "푸드트럭",
        "adminName": "스테이크",
        "openTime": "10:00",
        "closeTime": "20:00",
        "boothIntro": "스테이크 푸드트럭입니다!!",
        "boothImage": [
            "https://festino/39d929fc-1834-4066-9692-ed2d13b28dfd-steak-foodBooth1.jpg",
            "https://festino/099d87e1-4099-411d-84d3-9d7aad7b07b3-steak-foodBooth2.jpg"
        ],
        "markerNum": 51
        "location": "토비동산 앞",
        "isOpen": false
    },
    "success": true,
    "message": "푸드트럭 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "boothInfo": null,
    "success": false,
    "message": "푸드트럭 조회 시 DAO 검색 실패"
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
  - `boothList`: (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, markerNum, location, isOpen)
    - `boothId`: UUID
    - `boothName`: String
    - `adminCategory`: String
    - `adminName`: String
    - `openTime`: String
    - `closeTime`: String
    - `boothIntro`: String
    - `boothImage`: String
    - `markerNum`: Integer
    - `location`: String
    - `isOpen`: Boolean
- **Response Success Example:**
```json
{
    "boothInfo": [
        {
            "boothId": "bcb6ddc2-1116-4729-a643-fa8f3bb5408f",
            "boothName": "컴공 선생",
            "adminCategory": "야간부스",
            "adminName": "컴퓨터공학부",
            "openTime": "18:00",
            "closeTime": "24:00",
            "boothIntro": "코딩 싫어 코딩 안돼 코딩 멈춰!!!!",
            "boothImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/d4e9b5c4-8b42-425a-9726-f526c415f257-computerLogo-nightBooth.jpg",
            "markerNum": 1,
            "location": "운동장",
            "isOpen": true
        },
        {
            "boothId": "af434c51-aff5-4401-836b-165087d1dde2",
            "boothName": "어쿠스틱",
            "adminCategory": "주간부스",
            "adminName": "소리새",
            "openTime": "12:00",
            "closeTime": "18:00",
            "boothIntro": "한국공학대학교 어쿠스틱 동아리 소리새입니다.",
            "boothImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/4dd2a305-2f5b-4916-b9d2-78a5ebc9c194-sorisae-dayBooth.jpg",
            "markerNum": 21,
            "location": "C동 앞",
            "isOpen": true
        },
        {
            "boothId": "7236f43a-575d-4f4e-bb21-19557365c99c",
            "boothName": "cookie and coffee",
            "adminCategory": "푸드트럭",
            "adminName": "커피",
            "openTime": "10:00",
            "closeTime": "20:00",
            "boothIntro": "커피 푸드트럭입니다.",
            "boothImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/9364e6d1-68cf-44cc-ac02-ee9f7ea69e9e-coffee-foodBooth1.webp",
            "markerNum": 51,
            "location": "D동 앞",
            "isOpen": true
        },
       "..."
    ],
    "success": true,
    "message": "전체 부스 조회 성공"
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "전체 부스 조회 실",
    "boothInfo": null
}
```
### 5. Get Night Booth Reservation
**\- 예약 시 야간 부스 전체 조회**
- **EndPoint:** `/main/booth/night/reservation/all`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothInfo` (boothId, adminName, boothImage, totalReservationNum, isOpen)
      - `boothId`: UUID (unique)
      - `adminName`: String
      - `boothImage`: List<String>
      - `totalReservationNum`: Integer
      - `isOpen`: Boolean
- **Response Success Example:**
```json
{
    "boothInfo": [
        {
            "boothId": "4c0fdc4d-4a3d-4ba7-acc3-0d5d46d7f6f1",
            "adminName": "메카트로닉스공학과",
            "boothImage": "https://festino/ba46faf0-bd78-4a78-a68b-3980304dc45e-mecatronic-nightBooth.jpg",
            "totalReservationNum": 11,
            "isOpen": true
        },
        {
            "boothId": "0b463039-6b58-4461-8ae4-d3c63de799a8",
            "adminName": "경영학과",
            "boothImage": "",
            "totalReservationNum": 1,
            "isOpen": false
        },
       "..."
    ],
    "success": true,
    "message": "야간 부스 저장 성공"
}
```
- **Response Failure Example:**
```json
{
    "boothInfo": null,
    "success": false,
    "message": "야간 부스 저장 시 DAO 저장 실패"
}
```
### 6. Get Day Booths
**\- 주간 부스 전체 조회**
- **EndPoint:** `/main/booth/day/all`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothList` (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, markerNum, location, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: String
      - `markerNum`: Integer
      - `location`: String
      - `isOpen`: Boolean
- **Response Success Example:**
```json
{
    "success": true,
    "message": "전체 주간부스 조회 성공",
    "boothList": [
        {
            "boothId": "af434c51-aff5-4401-836b-165087d1dde2",
            "boothName": "어쿠스틱",
            "adminCategory": "주간부스",
            "adminName": "소리새",
            "openTime": "12:00",
            "closeTime": "18:00",
            "boothIntro": "한국공학대학교 어쿠스틱 동아리 소리새입니다.",
            "boothImage": "https://festino/4dd2a305-2f5b-4916-b9d2-78a5ebc9c194-sorisae-dayBooth.jpg",
            "markerNum": 21,
            "location": "C동 앞",
            "isOpen": true
        },
        {
            "boothId": "d63708e0-5f4e-4c10-9465-e8cb10b7fd84",
            "boothName": "쇼미더머니",
            "adminCategory": "주간부스",
            "adminName": "미러스",
            "openTime": "12:00",
            "closeTime": "18:00",
            "boothIntro": "한국공학대학교 힙합 동아리 미러스입니다.",
            "boothImage": "https://festino/d7cf5249-b6f9-4575-bb51-6e4cdf525d6c-mirus-dayBooth2.jpg",
            "markerNum": 22,
            "location": "체육관 앞",
            "isOpen": true
        },
       "..."
    ]
}
```
- **Response Failure Example:**
```json
{
    "boothInfo": null,
    "success": false,
    "message": "전체 주간부스 조회 실패"
}
```
### 7. Get Night Booths
**\- 야간 부스 전체 조회**
- **EndPoint:** `/main/booth/night/all`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothList` (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, markerNum, location, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: String
      - `markerNum`: Integer
      - `location`: String
      - `isOpen`: Boolean
- **Response Success Example:**
```json
{
    "success": true,
    "message": "전체 야간부스 조회 성공",
    "boothList": [
        {
            "boothId": "bcb6ddc2-1116-4729-a643-fa8f3bb5408f",
            "boothName": "컴공 선생",
            "adminCategory": "야간부스",
            "adminName": "컴퓨터공학부",
            "openTime": "18:00",
            "closeTime": "24:00",
            "boothIntro": "코딩 싫어 코딩 안돼 코딩 멈춰!!!!",
            "boothImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/d4e9b5c4-8b42-425a-9726-f526c415f257-computerLogo-nightBooth.jpg",
            "markerNum": 1,
            "location": "운동장",
            "isOpen": true
        },
        {
            "boothId": "a1084779-1d3b-4846-8bf7-64f2731f6bbb",
            "boothName": "생화공 부스",
            "adminCategory": "야간부스",
            "adminName": "생명화학공학과",
            "openTime": "18:00",
            "closeTime": "24:00",
            "boothIntro": "한국공학대학교 제25대 생명화학공학과 학생회 Winn!",
            "boothImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/e8c94ee7-3e7e-4bd8-8f8f-9af7dd078e98-biometic-nightBooth.jpg",
            "markerNum": 2,
            "location": "운동장",
            "isOpen": true
        },
       "..."
    ]
}
```
- **Response Failure Example:**
```json
{
    "boothInfo": null,
    "success": false,
    "message": "전체 야간부스 조회 실패"
}
```
### 8. Get Food Booths
**\- 푸드트럭 전체 조회**
- **EndPoint:** `/main/booth/food/all`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothList` (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, markerNum, location, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: String
      - `markerNum`: Integer
      - `location`: String
      - `isOpen`: Boolean
- **Response Success Example:**
```json
{
    "success": true,
    "message": "전체 푸드트럭 조회 성공",
    "boothList": [
        {
            "boothId": "7236f43a-575d-4f4e-bb21-19557365c99c",
            "boothName": "cookie and coffee",
            "adminCategory": "푸드트럭",
            "adminName": "커피",
            "openTime": "10:00",
            "closeTime": "20:00",
            "boothIntro": "커피 푸드트럭입니다.",
            "boothImage": "https://festino/9364e6d1-68cf-44cc-ac02-ee9f7ea69e9e-coffee-foodBooth1.webp",
            "markerNum": 51,
            "location": "D동 앞",
            "isOpen": true
        },
        {
            "boothId": "92238570-dca6-48c8-aadc-9f4f0b9d0c5b",
            "boothName": "chicken and gangjeong",
            "adminCategory": "푸드트럭",
            "adminName": "치킨",
            "openTime": "10:00",
            "closeTime": "20:00",
            "boothIntro": "치킨 푸드트럭입니다.",
            "boothImage": "https://festino/096b4c70-64c1-4edc-96f0-f02c4691deb6-chicken-foodBooth1.jpeg",
            "markerNum": 52,
            "location": "토비동산 앞",
            "isOpen": true
        },
       "..."
    ]
}
```
- **Response Failure Example:**
```json
{
    "boothInfo": null,
    "success": false,
    "message": "전체 푸드트럭 조회 실패"
}
```
### 9. Get Facilities
**\- 편의시설 전체 조회**
- **EndPoint:** `/main/facility/all`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `facilityList` (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, markerNum, location, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: String
      - `markerNum`: Integer
      - `location`: String
      - `isOpen`: Boolean
- **Response Success Example:**
```json
{
    "facilityList": [
        {
            "boothId": "44a32e8b-620c-4e2b-93e9-4eae0176d12a",
            "boothName": "총학 티켓배부",
            "adminCategory": "편의시설",
            "adminName": "개발진",
            "openTime": "12:00",
            "closeTime": "22:00",
            "boothIntro": "총학입니다.",
            "boothImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/3776aa87-152e-48c5-a844-096dd34cd3ff-totalStudent-facility.jpg",
            "markerNum": 91,
            "location": "벙커 앞",
            "isOpen": true
        },
        {
            "boothId": "ef61c5b1-b01b-403e-86cc-c28d5ab21433",
            "boothName": "총학 술파는 곳",
            "adminCategory": "편의시설",
            "adminName": "개발진",
            "openTime": "18:00",
            "closeTime": "02:00",
            "boothIntro": "총학입니다.",
            "boothImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/3776aa87-152e-48c5-a844-096dd34cd3ff-totalStudent-facility.jpg",
            "markerNum": 92,
            "location": "운동장 구석",
            "isOpen": true
        },
       "..."
    ],
    "success": true,
    "message": "전체 편의시설 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "facilityList": null,
    "success": false,
    "message": "전체 편의시설 조회 실패"
}
```
### 10. Get facility
**\- 편의시설 디테일 조회**
- **EndPoint:** `/main/facility/{boothId}`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `facility` (boothId, boothName, openTime, closeTime, location, markerNum)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `openTime`: String
      - `closeTime`: String
      - `location`: String
      - `markerNum`: Integer
- **Response Success Example:**
```json
{
    "success": true,
    "message": "특정 편의시설 조회 성공",
    "facility": {
        "boothId": "44a32e8b-620c-4e2b-93e9-4eae0176d12a",
        "location": "벙커 앞",
        "markerNum": 91,
        "openTime": "12:00",
        "closeTime": "22:00",
        "boothName": "총학 티켓배부"
    }
}
```
- **Response Failure Example:**
```json
{
    "facility": null,
    "success": false,
    "message": "특정 편의시설 조회 실패"
}
```
