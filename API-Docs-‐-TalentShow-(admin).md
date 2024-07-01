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
  - `talentInfo`: Talent (talentId, talenName, showDate, showStartTime, showEndTime, talentImage, musicList)  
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
        "talentImage": "talentImage.png"
        "musicList": [
            {
                "title" : "Lext Level"
                "image" : "zespri.png"
                "youtubeLink" : "https://www.youtube.com/watch?v=FVSsFDzLNLA"
            },
            {
                "title" : "Lext Level"
                "image" : "zespri.png"
                "youtubeLink" : "https://www.youtube.com/watch?v=FVSsFDzLNLA"
            }
        ]
    },
    "success": true,
    "message": "동아리 공연 조회 성공"
}
```
### 2.Get ClubShow All
**\- 연예인 공연 전체 조회**
- **Endpoint:** `/admin/talent/{talentId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `talentList`: Talent (talentId, talenName, showDate, showStartTime, showEndTime, talentImage, musicList)  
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
    "talentList": [
        {
            "talentId": "bed7ba3c-0e94-4cc6-9d66-1c85d0a5c7ca",
            "talentName": "에스파",
            "showDate": "000",
            "showStartTime": "18:30",
            "showEndTime": "19:30",
            "talentImage": "talentImage.png",
            "musicList": [
                {
                    "title" : "Lext Level"
                    "image" : "zespri.png"
                    "youtubeLink" : "https://www.youtube.com/watch?v=FVSsFDzLNLA"
                },
                {
                    "title" : "Lext Level"
                    "image" : "zespri.png"
                    "youtubeLink" : "https://www.youtube.com/watch?v=FVSsFDzLNLA"
                }
            ]
        }
    ]
    "success": true,
    "message": "동아리 공연 조회 성공"
}
```
### 3.Save ClubShow
**\- 연예인 공연 저장**
- **Endpoint:** `/admin/talent/show`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `talentInfo`: Talent (talentId, talenName, showDate, showStartTime, showEndTime, talentImage, musicList)  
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
        "talentImage": "talentImage.png"
        "musicList": [
            {
                "title" : "Lext Level"
                "image" : "zespri.png"
                "youtubeLink" : "https://www.youtube.com/watch?v=FVSsFDzLNLA"
            },
            {
                "title" : "Lext Level"
                "image" : "zespri.png"
                "youtubeLink" : "https://www.youtube.com/watch?v=FVSsFDzLNLA"
            }
        ]
    },
    "success": true,
    "message": "동아리 공연 조회 성공"
}
```