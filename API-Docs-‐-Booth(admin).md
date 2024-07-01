# API Documentation 
# Endpoints
### 1. Save DayBooth
**\- 주간부스 등록**

- **Endpoint:** `/admin/booth/day`
- **Method:** `POST`
- **Request:** 
  - `boothName` : String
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
    "adminName" : "산탁구",
    "boothImage" : "Image",
    "boothIntro" : "등록?",
    "boothName" : "산탁구 화이팅",
    "openTime" : "01:00",
    "closeTime" : "12:00",
    "location" : "123",
    "isOpen" : "true",
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothId` : UUID (unique)
- **Response Example:**
#### 성공
```json
{
    "success": true,
    "message": "주간부스 등록 성공",
    "boothId": "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
#### 실패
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
    "adminName" : "간지",
    "boothImage" : "Image",
    "boothIntro" : "수정?",
    "boothName" : "간지 화이팅",
    "openTime" : "01:00",
    "closeTime" : "12:00",
    "location" : "123",
    "isOpen" : "true",
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothId` : UUID (unique)
- **Response Example:**
#### 성공
```json
{
    "success": true,
    "message": "주간부스 수정 성공",
    "boothId": "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
#### 실패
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
  - `boothInfo` (boothId, boothName, adminName, openTime, closeTime, boothIntro, boothImage, location, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `adminName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: String
      - `location`: String
      - `isOpen`: Boolean
- **Response Example:**
#### 성공
```json
{
    "boothInfo": {
 	   "boothId": "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
 	   "adminName" : "간지",
 	   "boothImage" : "Image",
 	   "boothIntro" : "수정?",
 	   "boothName" : "간지 화이팅",
 	   "openTime" : "01:00",
 	   "closeTime" : "12:00",
 	   "location" : "123",
 	   "isOpen" : "true",
    },
    "success": true,
    "message": "주간부스 조회 성공"
}
```
#### 실패
```json
{
    "boothInfo": null,
    "success": false,
    "message": "주간부스 조회 시 DAO 검색 실패"
}
```


### 4. Save FoodBooth
**\- 푸드트럭 등록**

- **Endpoint:** `/admin/booth/food`
- **Method:** `POST`
- **Request:** 
  - `boothName` : String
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
    "openTime" : "01:00",
    "closeTime" : "12:00",
    "location" : "123",
    "isOpen" : "true",
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothId` : UUID (unique)
- **Response Example:**
#### 성공
```json
{
    "success": true,
    "message": "푸드트럭 등록 성공",
    "boothId": "ea8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
#### 실패
```json
{
    "success": false,
    "message": "푸드트럭 등록 시 DAO 저장 실패",
    "boothId": null
}
```

### 5. Update FoodBooth
**\- 푸드트럭 수정**

- **Endpoint:** `/admin/booth/food`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID (unique)
  - `boothName` : String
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
    "openTime" : "01:00",
    "closeTime" : "12:00",
    "location" : "123",
    "isOpen" : "true",
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothId` : UUID (unique)
- **Response Example:**
#### 성공
```json
{
    "success": true,
    "message": "푸드트럭 수정 성공",
    "boothId": "ea8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
#### 실패
```json
{
    "success": false,
    "message": "푸드트럭 수정 시 DAO 저장 실패",
    "boothId": null
}
```
### 6. Get FoodBooth
**\- 푸드트럭 조회**

- **Endpoint:** `/admin/booth/food/{boothId}`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothInfo` (boothId, boothName, openTime, closeTime, boothIntro, boothImage, location, isOpen)
      - `boothId`: UUID (unique)
      - `boothName`: String
      - `openTime`: String
      - `closeTime`: String
      - `boothIntro`: String
      - `boothImage`: String
      - `location`: String
      - `isOpen`: Boolean
- **Response Example:**
#### 성공
```json
{
    "boothInfo": {
 	  	"boothId": "ea8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
  	  	"boothImage" : "Image",
  	  	"boothIntro" : "수정?",
  	  	"boothName" : "아이스크림",
  	  	"openTime" : "01:00",
 	  	"closeTime" : "12:00",
 	  	"location" : "123",
		"isOpen" : "true",
    },
    "success": true,
    "message": "푸드트럭 조회 성공"
}
```
#### 실패
```json
{
    "boothInfo": null,
    "success": false,
    "message": "푸드트럭 조회 시 DAO 검색 실패"
}
```

### 7. Save NightBooth
**\- 야간부스 등록**

- **Endpoint:** `/admin/booth/night`
- **Method:** `POST`
- **Request:** 
  - `boothName` : String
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
#### 성공
```json
{
    "success": true,
    "message": "야간부스 등록 성공",
    "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
#### 실패
```json
{
    "success": false,
    "message": "야간부스 등록 시 DAO 저장 실패",
    "boothId": null
}
```


### 8. Update NightBooth
**\- 야간부스 수정**

- **Endpoint:** `/admin/booth/night`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID (unique)
  - `boothName` : String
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
    "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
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
#### 성공
```json
{
    "success": true,
    "message": "야간부스 수정 성공",
    "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
}
```
#### 실패
```json
{
    "success": false,
    "message": "야간부스 수정 시 DAO 저장 실패",
    "boothId": null
}
```

### 9. Get NightBooth
**\- 야간부스 조회**

- **Endpoint:** `/admin/booth/night/{boothId}`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothInfo` (boothId, boothName, adminName, openTime, closeTime, boothIntro, boothImage, location, isOpen, isOrder, isReservation, totalReservationNum)
      - `boothId`: UUID (unique)
      - `boothName`: String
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
#### 성공
```json
{
    "boothInfo": {
        "boothId": "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
        "boothName": "컴공 화이팅",
        "adminName": "한국공대~",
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
#### 실패
```json
{
    "boothInfo": null,
    "success": false,
    "message": "야간부스 조회 시 DAO 검색 실패"
}
```