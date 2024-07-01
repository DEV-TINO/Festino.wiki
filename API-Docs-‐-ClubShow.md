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
  - `clubInfo`: Club (clubId, clubName, showDate, showStartTime, showEndTime, clubImage) 
    - `clubId` : UUID (unique)
    - `clubName` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `clubImage` : String
- **Response Example:**
```json
{
    "clubInfo": {
        "clubId": "bed7ba3c-0e94-4cc6-9d66-1c85d0a5c7ca",
        "clubName": "개발동아리",
        "showDate": "000",
        "showStartTime": "18:30",
        "showEndTime": "19:30",
        "clubImage": "clubImage.png",
        "createAt": "2024-07-01T18:04:43.6352831",
        "updateAt": "2024-07-01T18:04:43.6352831"
    },
    "success": true,
    "message": "동아리 공연 조회 성공"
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
  - `clubList`: Club (clubId, clubName, showDate, showStartTime, showEndTime, clubImage) 
    - `clubId` : UUID (unique)
    - `clubName` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `clubImage` : String
- **Response Example:**
```json
{
    "clubList": [
        {
            "clubId": "c1666f4c-fef5-45c2-9180-105e6ed537f2",
            "clubName": "개발동아리",
            "showDate": "000",
            "showStartTime": "18:30",
            "showEndTime": "19:30",
            "clubImage": "clubImage.png",
            "createAt": "2024-07-01T18:04:34.035001",
            "updateAt": "2024-07-01T18:04:34.035001"
        },
        {
            "clubId": "c1666f4c-fef5-45c2-9180-105e6ed537f2",
            "clubName": "개발동아리",
            "showDate": "000",
            "showStartTime": "18:30",
            "showEndTime": "19:30",
            "clubImage": "clubImage.png",
            "createAt": "2024-07-01T18:04:34.035001",
            "updateAt": "2024-07-01T18:04:34.035001"
        }
    ],
    "success": true,
    "message": "동아리 공연 전체 조회 성공"
}
```