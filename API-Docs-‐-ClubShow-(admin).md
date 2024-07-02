# API Documentation

## Endpoints

### 1.Get ClubShow
**\- 동아리 공연 조회**
- **Endpoint:** `/admin/club/show/{clubId}`
- **Method:** `GET`
- **Request:** None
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
        "clubId": "bed7ba3c-0e94-4cc6-9d66-1c85d0a5c7ca",
        "clubName": "개발동아리",
        "showDate": "000",
        "showStartTime": "18:30",
        "showEndTime": "19:30",
        "isShowing": true,
        "clubImage": "clubImage.png"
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
            "clubId": "c1666f4c-fef5-45c2-9180-105e6ed537f2",
            "clubName": "개발동아리",
            "showDate": "000",
            "showStartTime": "18:30",
            "showEndTime": "19:30",
            "isShowing": true,
            "clubImage": "clubImage.png"
        },
        {
            "clubId": "c1666f4c-fef5-45c2-9180-105e6ed537f2",
            "clubName": "개발동아리",
            "showDate": "000",
            "showStartTime": "18:30",
            "showEndTime": "19:30",
            "isShowing": false,
            "clubImage": "clubImage.png"
        }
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
    "clubName" : "개발동아리",
    "showDate" : "000",
    "showStartTime" : "18:30",
    "showEndTime" : "19:30",
    "clubImage" : "clubImage.png"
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
    "message": "동아리 공연 저장 성공",
    "clubId": "ff2aefc0-072e-4278-b00d-b96beebacc96"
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
    "clubId": "c1666f4c-fef5-45c2-9180-105e6ed537f2",
    "clubName" : "수정된 동아리명",
    "showDate" : "111",
    "showStartTime" : "18:00",
    "showEndTime" : "19:00",
    "clubImage" : "image.png"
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
    "clubId": "c1666f4c-fef5-45c2-9180-105e6ed537f2",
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
    "clubId": "ff2aefc0-072e-4278-b00d-b96beebacc96"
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