# API Documentation 
## Endpoints
### 1. Get Reservation All
**\- 메뉴 전체조회**`

**\- type -정렬기준 : "all" 또는 "cancel"**

- **Endpoint:** `/admin/reservation/{type}/booth/{boothId}/`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `reservationInfo` (totalNum, isReservation, reservationList)
      - `totalNum`: Integer
      - `isReservation`: Boolean
      - `reservationList`(reservationId, userName, personCount, phoneNum, updateAt, reservationNum)
          - `reservationId` : UUID (unique) 
          - `userName` : String 
          - `personCount` : Integer 
          - `phoneNum` : String
          - `updateAt` : LocalDateTime 
          - `reservationNum` : Integer 

- **Response Example:**
- 성공
```json
{
    "reservationInfo": {
        "totalNum": 3,
        "isReservation": true,
        "reservationList": [
            {
                "reservationId": "b5997ba3-5870-4564-9a87-ce23cd8137fd",
                "userName": "김경민",
                "personCount": 4,
                "phoneNum": "01011112222",
                "updateAt": "2024-06-27T01:07:38.21122",
                "reservationNum": 2
            },
            {
                "reservationId": "2dea61ed-4fd0-495c-b80c-05f332fb1c26",
                "userName": "이승민",
                "personCount": 4,
                "phoneNum": "01022223333",
                "updateAt": "2024-07-14T09:49:17.497347",
                "reservationNum": 3
            },
            {
                "reservationId": "f71e0e71-1f2c-4214-b382-ddfd96308e01",
                "userName": "이승민",
                "personCount": 4,
                "phoneNum": "01022221112",
                "updateAt": "2024-07-14T18:44:08.018188",
                "reservationNum": 4
            }
        ]
    },
    "success": true,
    "message": "예약 전체조회 성공"
}
```
- 실패
```json
{
    "reservationInfo": null,
    "success": false,
    "message": "예약 전체조회 시 DAO 검색 실패"
}
```


### 2. Delete Reservation
**\- 예약 삭제**

- **Endpoint:** `/admin/reservation`
- **Method:** `DELETE`
- **Request:** 
  - `boothId` : UUID
  - `reservationId` : UUID
  - `isCancel` : Boolean
- **Request Example:**
```json
{
    "boothId" : "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "reservationId" : "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "isCancel" : false
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `deleteInfo` (boothId, isCancel)
      - `reservationId`: UUID (unique)
      - `isOpen`: Boolean
- **Response Example:**
- 성공
```json
{
    "deleteInfo": {
        "reservationId": "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
        "isCancel": true
    },
    "success": true,
    "message": "예약 삭제 성공"
}
```
- 실패
```json
{
    "success": false,
    "message": "에약 삭제  DAO 저장 실패",
    "deleteInfo": null
}
```


### 3. Save Reservation Restore
**\- 예약 복구**

- **Endpoint:** `/admin/reservation/restore`
- **Method:** `POST`
- **Request:** 
  - `boothId` : UUID
  - `reservationId` : UUID
  - `isCancel` : Boolean
- **Request Example:**
```json
{
    "boothId" : "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "reservationId" : "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "isCancel" : true
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `restoreInfo` (boothId, isCancel)
      - `reservationId`: UUID (unique)
      - `isCancel`: Boolean
- **Response Example:**
- 성공
```json
{
    "restoreInfo": {
        "reservationId": "da8ad9cb-6dbe-482a-abd7-8add24e5d7b2",
        "isCancel": false
    },
    "success": true,
    "message": "예약 복구 성공"
}
```
- 실패
```json
{
    "success": false,
    "message": "에약 복구 중 DAO 저장 실패",
    "restoreInfo": null
}
```


### 4. Update Reservation
**\- 예약 가능여부 수정**

- **Endpoint:** `/admin/reservation`
- **Method:** `PUT`
- **Request:** 
  - `boothId` : UUID
  - `isReservation` : Boolean
- **Request Example:**
```json
{
    "boothId" : "ca8ad9cb-6dbe-482a-abd7-8add24e5d7b2"
    "isReservation" : true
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
        "boothId": "3a44d49f-44c0-4939-b7e8-440544eb47b2",
        "isReservation": false
    },
    "success": true,
    "message": "예약 가능여부 수정 성공"
}
```
- 실패
```json
{
    "reservationInfo": null,
    "success": false,
    "message": "예약 가능여부 수정 시 DAO 저장 실패"
}
```