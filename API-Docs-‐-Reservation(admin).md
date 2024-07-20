# API Documentation 
## Endpoints
### 1. Get Reservation All
**\- 메뉴 전체조회**`

**\- type -정렬기준 : "all" 또는 "cancel"**

- **Endpoint:** `/admin/reservation/{type}/booth/{boothId}/`
- **Method:** `GET`
- **Request:** 
  - `boothId`: UUID (unique)
  - `type`: String
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `reservationInfo` (totalNum, isReservation, reservationList)
      - `reserveNum`: Integer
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
        "reserveNum": 9,
        "isReservation": true,
        "reservationList": [
            {
                "reservationId": "2b46fb7b-7720-4f2e-8051-ba930f1db4dd",
                "userName": "dd2",
                "personCount": 22,
                "phoneNum": "13231231212",
                "updateAt": "2024-07-14T13:10:17.991527",
                "isCancel": false
            },
            {
                "reservationId": "104ddc20-21b6-43be-9c01-d5aeb94d0b4e",
                "userName": "이희연",
                "personCount": 3,
                "phoneNum": "01011111111",
                "updateAt": "2024-07-17T16:18:09.00781",
                "isCancel": false
            },
           "..."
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
    "boothId" : "4c0fdc4d-4a3d-4ba7-acc3-0d5d46d7f6f1"
    "reservationId" : "af0f93f8-60ec-41d9-b041-3de8f3d67f8a"
    "isCancel" : false
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `deleteInfo` (boothId, isCancel)
      - `reservationId`: UUID (unique)
      - `isCancel`: Boolean
- **Response Example:**
- 성공
```json
{
    "deleteInfo": {
        "reservationId": "af0f93f8-60ec-41d9-b041-3de8f3d67f8a",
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
    "boothId" : "4c0fdc4d-4a3d-4ba7-acc3-0d5d46d7f6f1"
    "reservationId" : "af0f93f8-60ec-41d9-b041-3de8f3d67f8a"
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
        "reservationId": "af0f93f8-60ec-41d9-b041-3de8f3d67f8a",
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
    "boothId" : "4c0fdc4d-4a3d-4ba7-acc3-0d5d46d7f6f1"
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
        "boothId": "4c0fdc4d-4a3d-4ba7-acc3-0d5d46d7f6f1",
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