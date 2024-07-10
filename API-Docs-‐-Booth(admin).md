# API Documentation 
## Endpoints
### 1. Save DayBooth
**\- 주간부스 등록**

- **Endpoint:** `/admin/booth/day`
- **Method:** `POST`
- **Request:** 
  - `boothName` : String
  - `adminCategory` : String
  - `adminName` : String
  - `openTime` : String
  - `closeTime` : String
  - `location` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `isOpen` : Boolean
- **Request Example:**
```json
{
    "adminCategory" : "주간부스",
    "adminName" : "산탁구",
    "boothImage" : "Image",
    "boothIntro" : "등록?",
    "boothName" : "산탁구 화이팅",
    "openTime" : "01:00",
    "closeTime" : "12:00",
    "location" : "123",
    "isOpen" : "true"
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothId` : UUID (unique)
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "주간부스 등록 성공",
    "boothId": "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
- 실패
```json
{
    "success": false,
    "message": "주간부스 등록 시 DAO 저장 실패",
    "boothId": null
}
```


### 2. Update DayBooth
**\- 주간부스 수정**

- **Endpoint:** `/admin/booth/day`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID (unique)
  - `boothName` : String
  - `adminCategory` : String
  - `adminName` : String
  - `openTime` : String
  - `closeTime` : String
  - `location` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `isOpen` : Boolean
- **Request Example:**
```json
{
    "boothId": "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "adminCategory" : "주간부스",
    "adminName" : "간지",
    "boothImage" : "Image",
    "boothIntro" : "수정?",
    "boothName" : "간지 화이팅",
    "openTime" : "01:00",
    "closeTime" : "12:00",
    "location" : "123",
    "isOpen" : "true"
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothId` : UUID (unique)
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "주간부스 수정 성공",
    "boothId": "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
- 실패
```json
{
    "success": false,
    "message": "주간부스 수정 시 DAO 저장 실패",
    "boothId": null
}
```


### 3. Get DayBooth
**\- 주간부스 조회**

- **Endpoint:** `/admin/booth/day/{boothId}`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothInfo` (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, location, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: String
      - `location`: String
      - `isOpen`: Boolean
- **Response Example:**
- 성공
```json
{
    "boothInfo": {
 	   "boothId": "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
 	   "adminCategory" : "주간부스",
 	   "adminName" : "간지",
 	   "boothImage" : "Image",
 	   "boothIntro" : "수정?",
 	   "boothName" : "간지 화이팅",
 	   "openTime" : "01:00",
 	   "closeTime" : "12:00",
 	   "location" : "123",
 	   "isOpen" : "true"
    },
    "success": true,
    "message": "주간부스 조회 성공"
}
```
- 실패
```json
{
    "boothInfo": null,
    "success": false,
    "message": "주간부스 조회 시 DAO 검색 실패"
}
```

### 4. Get DayBooth All
**\- 주간부스 전체 조회**

- **Endpoint:** `/admin/booth/day/all`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothList` (boothId, boothName, adminCategory, adminName, openTime, closeTime, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `isOpen`: Boolean
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "주간부스 전체조회 성공",
    "boothList": [
        {
            "boothId": "688a5672-b7be-427f-b33c-8356ced9955b",
            "adminCategory": "주간부스",
            "adminName": "컴공",
            "boothName": "컴공 화이팅",
            "openTime": "08:00",
            "closeTime": "14:00",
            "isOpen": false
        },
        {
            "boothId": "ad7bf1ab-5079-46b3-9aac-aca5182c4ab6",
            "adminCategory": "주간부스",
            "adminName": "컴공",
            "boothName": "컴공 화이팅",
            "openTime": "08:00",
            "closeTime": "14:00",
            "isOpen": false
        }
    ]
}
```
- 실패
```json
{
    "boothInfo": null,
    "success": false,
    "message": "주간부스 전체 조회 시 DAO 검색 실패"
}
```


### 5. Save FoodBooth
**\- 푸드트럭 등록**

- **Endpoint:** `/admin/booth/food`
- **Method:** `POST`
- **Request:** 
  - `boothName` : String
  - `adminName` : String
  - `adminCategory` : String
  - `openTime` : String
  - `closeTime` : String
  - `location` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `isOpen` : Boolean
- **Request Example:**
```json
{
    "boothImage" : "Image",
    "boothIntro" : "등록?",
    "boothName" : "소떡소떡",
    "adminCategory" : "푸드트럭",
    "adminName" : "유수현",
    "openTime" : "01:00",
    "closeTime" : "12:00",
    "location" : "123",
    "isOpen" : "true"
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothId` : UUID (unique)
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "푸드트럭 등록 성공",
    "boothId": "ea8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
- 실패
```json
{
    "success": false,
    "message": "푸드트럭 등록 시 DAO 저장 실패",
    "boothId": null
}
```


### 6. Update FoodBooth
**\- 푸드트럭 수정**

- **Endpoint:** `/admin/booth/food`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID (unique)
  - `boothName` : String
  - `adminName` : String
  - `adminCategory` : String
  - `openTime` : String
  - `closeTime` : String
  - `location` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `isOpen` : Boolean
- **Request Example:**
```json
{
    "boothId": "ea8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "boothImage" : "Image",
    "boothIntro" : "수정?",
    "boothName" : "아이스크림",
    "adminCategory" : "푸드트럭",
    "adminName" : "유수현",
    "openTime" : "01:00",
    "closeTime" : "12:00",
    "location" : "123",
    "isOpen" : "true"
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothId` : UUID (unique)
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "푸드트럭 수정 성공",
    "boothId": "ea8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
- 실패
```json
{
    "success": false,
    "message": "푸드트럭 수정 시 DAO 저장 실패",
    "boothId": null
}
```
### 7. Get FoodBooth
**\- 푸드트럭 조회**

- **Endpoint:** `/admin/booth/food/{boothId}`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothInfo` (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, location, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: String
      - `location`: String
      - `isOpen`: Boolean
- **Response Example:**
- 성공
```json
{
    "boothInfo": {
 	  	"boothId": "ea8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
  	  	"boothImage" : "Image",
  	  	"boothIntro" : "수정?",
  	  	"boothName" : "아이스크림",
  	  	"adminCategory" : "푸드트럭",
  	  	"adminName" : "유수현",
  	  	"openTime" : "01:00",
 	  	"closeTime" : "12:00",
 	  	"location" : "123",
		"isOpen" : "true"
    },
    "success": true,
    "message": "푸드트럭 조회 성공"
}
```
- 실패
```json
{
    "boothInfo": null,
    "success": false,
    "message": "푸드트럭 조회 시 DAO 검색 실패"
}
```

### 8. Get FoodBooth All
**\- 푸드트럭 전체 조회**

- **Endpoint:** `/admin/booth/food/all`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothList` (boothId, boothName, adminCategory, adminName, openTime, closeTime, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `isOpen`: Boolean
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "푸드트럭 전체조회 성공",
    "boothList": [
        {
            "boothId": "da67edbc-9ea4-4001-b773-22449484a59a",
            "adminCategory": "푸드트럭",
            "adminName": "김태건",
            "boothName": "김태건 바보",
            "openTime": "01:00",
            "closeTime": "02:00",
            "isOpen": false
        },
        {
            "boothId": "f7a1d557-8fdd-4173-a635-5735e98514cf",
            "adminCategory": "푸드트럭",
            "adminName": "유수현",
            "boothName": "유수현 화이팅",
            "openTime": "08:00",
            "closeTime": "14:00",
            "isOpen": true
        }
    ]
}
```
- 실패
```json
{
    "boothInfo": null,
    "success": false,
    "message": "푸드트럭 전체 조회 시 DAO 검색 실패"
}
```


### 9. Save NightBooth
**\- 야간부스 등록**

- **Endpoint:** `/admin/booth/night`
- **Method:** `POST`
- **Request:** 
  - `boothName` : String
  - `adminCategory` : String
  - `adminName` : String
  - `openTime` : String
  - `closeTime` : String
  - `location` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `isOrder` : Boolean
  - `isOpen` : Boolean
  - `isReservation` : Boolean
- **Request Example:**
```json
{
    "adminCategory" : "야간부스",
    "adminName" : "컴공",
    "boothImage" : "Image",
    "boothIntro" : "등록?",
    "boothName" : "컴공 화이팅",
    "openTime" : "01:00",
    "closeTime" : "12:00",
    "location" : "123",
    "isOpen" : "true",
    "isReservation" : "true",
    "isOrder" : true
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothId` : UUID (unique)
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "야간부스 등록 성공",
    "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
- 실패
```json
{
    "success": false,
    "message": "야간부스 등록 시 DAO 저장 실패",
    "boothId": null
}
```


### 10. Update NightBooth
**\- 야간부스 수정**

- **Endpoint:** `/admin/booth/night`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID (unique)
  - `boothName` : String
  - `adminCategory` : String
  - `adminName` : String
  - `openTime` : String
  - `closeTime` : String
  - `location` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `isOrder` : Boolean
  - `isOpen` : Boolean
  - `isReservation` : Boolean
- **Request Example:**
```json
{
    "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
    "adminCategory" : "야간부스",
    "adminName" : "소공",
    "boothImage" : "Image",
    "boothIntro" : "수정?",
    "boothName" : "소공 화이팅",
    "openTime" : "01:00",
    "closeTime" : "12:00",
    "location" : "123",
    "isOpen" : "true",
    "isReservation" : "true",
    "isOrder" : true
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothId` : UUID (unique)
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "야간부스 수정 성공",
    "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
- 실패
```json
{
    "success": false,
    "message": "야간부스 수정 시 DAO 저장 실패",
    "boothId": null
}
```

### 11. Get NightBooth
**\- 야간부스 조회**

- **Endpoint:** `/admin/booth/night/{boothId}`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothInfo` (boothId, boothName, adminCategory, adminName, openTime, closeTime, boothIntro, boothImage, location, isOpen, isOrder, isReservation, totalReservationNum)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: String
      - `location`: String
      - `isOpen`: Boolean
      - `isOrder`: Boolean
      - `isReservation`: Boolean
      - `totalReservationNum`: Integer
- **Response Example:**
- 성공
```json
{
    "boothInfo": {
        "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
        "boothName": "컴공 화이팅",
        "adminCategory": "야간부스",
        "adminName": "소공",
        "openTime": "01:00",
        "closeTime": "12:00",
        "boothIntro": "수정?",
        "boothImage": "Image",
        "location": "123",
        "isOpen": true,
        "isOrder": true,
        "isReservation": true,
        "totalReservationNum": 0
    },
    "success": true,
    "message": "야간부스 조회 성공"
}
```
- 실패
```json
{
    "boothInfo": null,
    "success": false,
    "message": "야간부스 조회 시 DAO 검색 실패"
}
```

### 12. Get NightBooth All
**\- 야간부스 전체 조회**

- **Endpoint:** `/admin/booth/night/all`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothList` (boothId, boothName, adminCategory, adminName, openTime, closeTime, isOpen, isOrder, isReservation)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminCategory`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `isOpen`: Boolean
      - `isOrder`: Boolean
      - `isReservation`: Boolean
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "야간부스 전체 조회 성공",
    "boothInfo": [
        {
            "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
            "boothName": "컴공 화이팅",
            "adminCategory": "야간부스",
            "adminName": "컴공",
            "openTime": "01:00",
            "closeTime": "12:00",
            "isOpen": true,
            "isOrder": true,
            "isReservation": true,
        },
        {
            "boothId": "fa8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
            "boothName": "소공 화이팅",
            "adminCategory": "야간부스",
            "adminName": "소공",
            "openTime": "03:00",
            "closeTime": "11:00",
            "isOpen": true,
            "isOrder": false,
            "isReservation": false,
        }
    ]
}
```
- 실패
```json
{
    "boothInfo": null,
    "success": false,
    "message": "야간부스 전체 조회 시 DAO 검색 실패"
}
```

### 13. Update DayBooth Open
**\- 주간 부스 운영 중 여부 수정**

- **Endpoint:** `/admin/booth/day/open`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID
  - `isOpen` : Boolean
- **Request Example:**
```json
{
    "boothId" : "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "isOpen" : false
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `openInfo` (boothId, isOpen)
      - `boothId`: UUID (unique)
      - `isOpen`: Boolean
- **Response Example:**
- 성공
```json
{
    "openInfo": {
        "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
        "isOpen": true
    },
    "success": true,
    "message": "주간부스 운영 중 여부 수정 성공"
}
```
- 실패
```json
{
    "success": false,
    "message": "주간부스 운영 중 여부 수정 실패",
    "openInfo": null
}
```

### 14. Update FoodBooth Open
**\- 야간 부스 운영 중 여부 수정**

- **Endpoint:** `/admin/booth/food/open`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID
  - `isOpen` : Boolean
- **Request Example:**
```json
{
    "boothId" : "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "isOpen" : false
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `openInfo` (boothId, isOpen)
      - `boothId`: UUID (unique)
      - `isOpen`: Boolean
- **Response Example:**
- 성공
```json
{
    "openInfo": {
        "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
        "isOpen": true
    },
    "success": true,
    "message": "푸드트럭 운영 중 여부 수정 성공"
}
```
- 실패
```json
{
    "success": false,
    "message": "푸드트럭 운영 중 여부 수정 실패",
    "openInfo": null
}
```

### 15. Update NightBooth Open
**\- 야간 부스 운영 중 여부 수정**

- **Endpoint:** `/admin/booth/night/open`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID
  - `isOpen` : Boolean
- **Request Example:**
```json
{
    "boothId" : "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "isOpen" : false
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `openInfo` (boothId, isOpen)
      - `boothId`: UUID (unique)
      - `isOpen`: Boolean
- **Response Example:**
- 성공
```json
{
    "openInfo": {
        "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
        "isOpen": true
    },
    "success": true,
    "message": "야간부스 운영 중 여부 수정 성공"
}
```
- 실패
```json
{
    "success": false,
    "message": "야간부스 운영 중 여부 수정 실패",
    "openInfo": null
}
```

### 16. Update NightBooth Order
**\- 야간부스 주문가능 여부 수정**

- **Endpoint:** `/admin/booth/night/order`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID
  - `isOrder` : Boolean
- **Request Example:**
```json
{
    "boothId" : "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "isOrder" : false
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `orderInfo` (boothId, isOrder)
      - `boothId`: UUID (unique)
      - `isOrder`: Boolean
- **Response Example:**
- 성공
```json
{
    "orderInfo": {
        "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
        "isOrder": true
    },
    "success": true,
    "message": "야간부스 주문가능 여부 수정 성공"
}
```
- 실패
```json
{
    "success": false,
    "message": "야간부스 주문가능 여부 수정 실패",
    "orderInfo": null
}
```

### 17. Update NightBooth Reservation
**\- 야간부스 예약가능 여부 수정**

- **Endpoint:** `/admin/booth/night/reservation`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID
  - `isReservation` : Boolean
- **Request Example:**
```json
{
    "boothId" : "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "isReservation" : false
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `reservationInfo` (boothId, isReservation)
      - `boothId`: UUID (unique)
      - `isReservation`: Boolean
- **Response Example:**
- 성공
```json
{
    "reservationInfo": {
        "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
        "isReservation": true
    },
    "success": true,
    "message": "야간부스 예약가능 여부 수정 성공"
}
```
- 실패
```json
{
    "success": false,
    "message": "야간부스 예약가능 여부 수정 실패",
    "orderInfo": null
}
```
