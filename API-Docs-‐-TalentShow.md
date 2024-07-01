# API Documentation

## Endpoints

### 1.Get ClubShow
**\- 연예인 공연 조회**
- **Endpoint:** `/admin/talent/{talentId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `talentInfo`: Talent (talentId, talenName, showDate, showStartTime, showEndTime, talentImage, musicList, createAt, updateAt)  
    - `talentId` : UUID (unique)
    - `talentName` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `talentImage` : String
    - `musicList` : Music (title, image, youtubeLink)
      - `title` : String
      - `image` : String
      - `youtubeLink` : String
- **Response Example:**
```json
{
    "talentInfo": {
        "talentId": "bed7ba3c-0e94-4cc6-9d66-1c85d0a5c7ca",
        "talentName": "개발동아리",
        "showDate": "000",
        "showStartTime": "18:30",
        "showEndTime": "19:30",
        "talentImage": "talentImage.png",
        "createAt": "2024-07-01T18:04:43.6352831",
        "updateAt": "2024-07-01T18:04:43.6352831"
        "musicList": [
            {
                "title" : ""
                "title" : ""
                "title" : ""
            }
        ]
    },
    "success": true,
    "message": "동아리 공연 조회 성공"
}
```