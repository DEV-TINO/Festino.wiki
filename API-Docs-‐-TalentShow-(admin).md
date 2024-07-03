# API Documentation

## Endpoints

### 1.Get ClubShow
**\- 연예인 공연 조회**
- **Endpoint:** `/admin/talent/show/{talentId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `talentInfo`: Talent (talentId, talenName, talentImage, showDate, showStartTime, showEndTime, isShowing, musicList)  
    - `talentId` : UUID (unique)
    - `talentName` : String
    - `talentImage` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `isShowing` : true
    - `musicList` : Music (title, image, youtubeLink)
      - `title` : String
      - `image` : String
      - `youtubeLink` : String
- **Response success Example:**
```json
{
    "success": true,
    "message": "연예인 공연 조회 성공",
    "talentInfo": {
        "talentId": "5bd11677-aaf3-4b28-b388-9a6cc13915c3",
        "talentName": "NMIXX",
        "talentImage": "nmixx.png",
        "showDate": "2024/09/11",
        "showStartTime": "19:00",
        "showEndTime": "19:30",
        "isShowing": false,
        "musicList": [
            {
                "title": "Roller Coaster",
                "image": "rollerCoaster.png",
                "youtubeLink": "https://youtu.be/fqBAzCH4-9g?si=smYyb-g4DYOxyVUX"
            },
            {
                "title": "DASH",
                "image": "dash.png",
                "youtubeLink": "https://youtu.be/7UecFm_bSTU?si=0GSWMLQXWF9EMCxk"
            }
        ]
    }
}
```
- **Response fail Example:**
```json
{
    "success": false,
    "message": "연예인 공연 조회 시 DAO 검색 실패",
    "talentInfo": null
}
```
### 2.Get ClubShow All
**\- 연예인 공연 전체 조회**
- **Endpoint:** `/admin/talent/show/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `talentList`: Talent (talentId, talenName, talentImage, showDate, showStartTime, showEndTime, isShowing, musicList)  
    - `talentId` : UUID (unique)
    - `talentName` : String
    - `talentImage` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `isShowing` : true
    - `musicList` : Music (title, image, youtubeLink)
      - `title` : String
      - `image` : String
      - `youtubeLink` : String
- **Response success Example:**
```json
{
    "success": true,
    "message": "연예인 공연 전체 조회 성공",
    "talentList": [
        {
            "talentId": "5bd11677-aaf3-4b28-b388-9a6cc13915c3",
            "talentName": "NMIXX",
            "talentImage": "nmixx.png",
            "showDate": "2024/09/11",
            "showStartTime": "19:00",
            "showEndTime": "19:30",
            "isShowing": false,
            "musicList": [
                {
                    "title": "Roller Coaster",
                    "image": "rollerCoaster.png",
                    "youtubeLink": "https://youtu.be/fqBAzCH4-9g?si=smYyb-g4DYOxyVUX"
                },
                {
                    "title": "DASH",
                    "image": "dash.png",
                    "youtubeLink": "https://youtu.be/7UecFm_bSTU?si=0GSWMLQXWF9EMCxk"
                }
            ]
        }
    ]
}
```
- **Response fail Example:**
```json
{
    "success": false,
    "message": "연예인 공연 전체 조회 시 DAO 검색 실패",
    "talentList": null
}
```
### 3.Save ClubShow
**\- 연예인 공연 저장**
- **Endpoint:** `/admin/talent/show`
- **Method:** `POST`
- **Request:**
    - `talentName` : String
    - `talentImage` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `musicList` : Music (title, image, youtubeLink)
      - `title` : String
      - `image` : String
      - `youtubeLink` : String
- **Request Example:**
```json
{
    "talentName" : "NMIXX",
    "talentImage" : "nmixx.png",
    "showDate" : "2024/09/11",
    "showStartTime" : "19:00",
    "showEndTime" : "19:30",
    "musicList" : [
        {
            "title" : "Roller Coaster",
            "image" : "rollerCoaster.png",
            "youtubeLink" : "https://youtu.be/fqBAzCH4-9g?si=smYyb-g4DYOxyVUX"
        },
        {
            "title" : "DASH",
            "image" : "dash.png",
            "youtubeLink" : "https://youtu.be/7UecFm_bSTU?si=0GSWMLQXWF9EMCxk"
        }
    ]    
}
```
- **Response:**
  - `talentId`: UUID (unique)
  - `success`: Boolean
  - `message`: String
- **Response success Example:**
```json
{
    "talentId": "fdb46322-0782-4b86-a284-19af1b8439a5",
    "success": true,
    "message": "연예인 공연 저장 성공"
}
```
- **Response fail Example:**
```json
{
    "talentId": null,
    "success": false,
    "message": "연예인 공연 저장 시 DAO 생성 실패"
}
```
### 4.Update ClubShow
**\- 연예인 공연 수정**
- **Endpoint:** `/admin/talent/show`
- **Method:** `PUT`
- **Request:**
    - `talentId`: UUID (unique)
    - `talentName` : String
    - `talentImage` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `musicList` : Music (title, image, youtubeLink)
      - `title` : String
      - `image` : String
      - `youtubeLink` : String
- **Request Example:**
```json
{
    "talentId" : "fdb46322-0782-4b86-a284-19af1b8439a5",
    "talentName" : "NMIXX",
    "talentImage" : "nmixx2.png",
    "showDate" : "2024/09/11",
    "showStartTime" : "19:00",
    "showEndTime" : "19:40",
    "musicList" : [
        {
            "title" : "Roller Coaster",
            "image" : "rollerCoaster2.png",
            "youtubeLink" : "https://youtu.be/fqBAzCH4-9g?si=smYyb-g4DYOxyVUX"
        },
        {
            "title" : "DASH",
            "image" : "dash2.png",
            "youtubeLink" : "https://youtu.be/7UecFm_bSTU?si=0GSWMLQXWF9EMCxk"
        }
    ]    
}
```
- **Response:**
  - `talentId`: UUID (unique)
  - `success`: Boolean
  - `message`: String
- **Response success Example:**
```json
{
    "talentId": "fdb46322-0782-4b86-a284-19af1b8439a5",
    "success": true,
    "message": "연예인 공연 수정 성공"
}
```
- **Response fail Example:**
```json
{
    "talentId": null,
    "success": false,
    "message": "연예인 공연 수정 시 DAO 검색 실패"
}
```
### 5.Delete ClubShow
**\- 연예인 공연 삭제**
- **Endpoint:** `/admin/talent/show`
- **Method:** `DELETE`
- **Request:**
    - `talentId`: UUID (unique)
- **Request Example:**
```json
{
    "talentId" : "246ef5a7-e6a6-47ff-8a82-5ad2aa5b4db5"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
- **Response success Example:**
```json
{
    "success": true,
    "message": "연예인 공연 삭제 성공"
}
```
- **Response fail Example:**
```json
{
    "success": false,
    "message": "연예인 공연 삭제 시 DAO 검색 실패"
}
```