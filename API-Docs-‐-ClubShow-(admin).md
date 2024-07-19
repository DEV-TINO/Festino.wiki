# API Documentation

## Endpoints

### 1.Get ClubShow
**\- 동아리 공연 조회**
- **Endpoint:** `/admin/club/show/{clubId}`
- **Method:** `GET`
- **Request:** 
  - `clubId`: UUID (unique)
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `clubInfo`: Club (clubId, clubName, showDate, showStartTime, showEndTime, isShowing, clubImage) 
    - `clubId` : UUID (unique)
    - `clubName` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `isShowing` : Boolean
    - `clubImage` : String
- **Response Success Example:**
```json
{
    "clubInfo": {
        "clubId": "d121ef0b-73b7-4068-989d-a74ee852bf79",
        "clubName": "sorisae",
        "showDate": "2024/09/11",
        "showStartTime": "16:00",
        "showEndTime": "18:00",
        "isShowing": false,
        "clubImage": "https://festino/05933e80-7bf2-4afd-932b-1fde16e7087d-sorisae-dayBooth.jpg"
    },
    "success": true,
    "message": "동아리 공연 조회 성공"
}
```
- **Response Fail Example:**
```json
{
    "clubInfo": null,
    "success": false,
    "message": "동아리 공연 조회 시 DAO 검색 실패"
}
```
### 2.Get All ClubShow
**\- 동아리 공연 전체 조회**
- **Endpoint:** `/admin/club/show/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `clubList`: Club (clubId, clubName, showDate, showStartTime, showEndTime, isShowing, clubImage) 
    - `clubId` : UUID (unique)
    - `clubName` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `isShowing` : Boolean
    - `clubImage` : String
- **Response Success Example:**
```json
{
    "clubList": [
        {
            "clubId": "d121ef0b-73b7-4068-989d-a74ee852bf79",
            "clubName": "sorisae",
            "showDate": "2024/09/11",
            "showStartTime": "16:00",
            "showEndTime": "18:00",
            "isShowing": false,
            "clubImage": "https://festino/05933e80-7bf2-4afd-932b-1fde16e7087d-sorisae-dayBooth.jpg"
        },
        {
            "clubId": "2529e473-8fd7-4313-a26e-aa8087c2c3c2",
            "clubName": "MIRUS",
            "showDate": "2024/09/11",
            "showStartTime": "14:00",
            "showEndTime": "16:00",
            "isShowing": false,
            "clubImage": "https://festino/e4383441-0b04-4df7-933c-2a4fcdb96643-mirus-dayBooth2.jpg"
        },
       "..."
    ],
    "success": true,
    "message": "동아리 공연 전체 조회 성공"
}
```
- **Response Fail Example:**
```json
{
    "clubList": null,
    "success": false,
    "message": "동아리 공연 전체 조회 시 DAO 검색 실패"
}
```
### 3.Save ClubShow
**\- 동아리 공연 저장**
- **Endpoint:** `/admin/club/show`
- **Method:** `POST`
- **Request:**
  - `clubName` : String
  - `showDate` : String
  - `showStartTime` : String
  - `showEndTime` : String
  - `clubImage` : String
- **Request Example:**
```json
{
    "clubName" : "gan.g",
    "showDate" : "2024/09/13",
    "showStartTime" : "16:00",
    "showEndTime" : "18:00",
    "clubImage" : "https://festino/996efaa4-6c91-4bc3-b00a-2d25722c83f3-gan-g.jpg"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `clubId` : UUID (unique)
- **Response Success Example:**
```json
{
    "success": true,
    "clubId": "abb6f0bc-f798-4c5e-a69b-2706b3b90168",
    "message": "동아리 공연 저장 성공"
}
```
- **Response Fail Example:**
```json
{
    "success": false,
    "message": "동아리 공연 저장 시 DAO 생성 실패",
    "clubId": null
}
```
### 4.Update ClubShow
**\- 동아리 공연 수정**
- **Endpoint:** `/admin/club/show`
- **Method:** `PUT`
- **Request:**
  - `clubId` : UUID (unique)
  - `clubName` : String
  - `showDate` : String
  - `showStartTime` : String
  - `showEndTime` : String
  - `clubImage` : String
- **Request Example:**
```json
{
    "clubId" : "abb6f0bc-f798-4c5e-a69b-2706b3b90168",
    "clubName" : "gan.g",
    "showDate" : "2024/09/13",
    "showStartTime" : "14:00",
    "showEndTime" : "16:00",
    "clubImage" : "https://festino/996efaa4-6c91-4bc3-b00a-2d25722c83f3-gan-g.jpg"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `clubId` : UUID (unique)
- **Response Success Example:**
```json
{
    "success": true,
    "clubId": "abb6f0bc-f798-4c5e-a69b-2706b3b90168",
    "message": "동아리 공연 수정 성공"
}
```
- **Response Fail Example:**
```json
{
    "success": false,
    "clubId": null,
    "message": "동아리 공연 수정 시 DAO 검색 실패"
}
```
### 5.Delete ClubShow
**\- 동아리 공연 삭제**
- **Endpoint:** `/admin/club/show`
- **Method:** `DELETE`
- **Request:**
  - `clubId` : UUID (unique)
- **Request Example:**
```json
{
    "clubId": "abb6f0bc-f798-4c5e-a69b-2706b3b90168"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
- **Response Success Example:**
```json
{
    "success": true,
    "message": "동아리 공연 삭제 성공"
}
```
- **Response Fail Example:**
```json
{
    "success": false,
    "message": "동아리 공연 삭제 시 DAO 검색 실패"
}
```