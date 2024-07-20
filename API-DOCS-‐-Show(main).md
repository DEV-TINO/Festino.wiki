# API Documentation

## Endpoints

### 1. Get Club Show
**\- 날짜 별 동아리 타임 테이블 전체 조회**

- **EndPoint:** `/main/club/all/date/{day}`
- **Method:** `GET`
- **Request:** 
  - `day`: int
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `clubInfo`: Club (clubId, performer, showDate, showStartTime, showEndTime, isShowing, clubImage, clubDescription, instagram) 
    - `clubId` : UUID (unique)
    - `performer` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `isShowing` : Boolean
    - `clubImage` : String
    - `clubDescription` : String
    - `instagram` : String
- **Response Success Example:**
```json
{
    "showInfo": [
        {
            "clubId": "d121ef0b-73b7-4068-989d-a74ee852bf79",
            "performer": "sorisae",
            "showDate": "2024/09/11",
            "showStartTime": "16:00",
            "showEndTime": "18:00",
            "clubImage": "https://festino/05933e80-7bf2-4afd-932b-1fde16e7087d-sorisae-dayBooth.jpg",
            "clubDescription": "한국공학대학교 어쿠스틱 버스킹 동아리 소리새입니다.",
            "instagram": "@sorisae_tuk",
            "isShowing": false
        },
        {
            "clubId": "2529e473-8fd7-4313-a26e-aa8087c2c3c2",
            "performer": "MIRUS",
            "showDate": "2024/09/11",
            "showStartTime": "14:00",
            "showEndTime": "16:00",
            "clubImage": "https://festino/e4383441-0b04-4df7-933c-2a4fcdb96643-mirus-dayBooth2.jpg",
            "clubDescription": "한국공학대학교 힙합 동아리 MIRUS입니다.",
            "instagram": "@mirus_tuk",
            "isShowing": false
        }
    ],
    "success": true,
    "message": "동아리 타임 테이블 성공"
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "동아리 타임 테이블 실패",
    "boothInfo": null
}
```
### 2. Get Talent Show
**\- 연예인 타임 테이블 전 조회**

- **EndPoint:** `/main/talent/all/date/{day}`
- **Method:** `GET`
- **Request:** 
  - `day`: int
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `talentInfo`: Talent (talentId, performer, talentImage, showDate, showStartTime, showEndTime, isShowing, musicList)  
    - `talentId` : UUID (unique)
    - `performer` : String
    - `talentImage` : String
    - `showDate` : String
    - `showStartTime` : String
    - `showEndTime` : String
    - `isShowing` : Boolean
    - `musicList` : Music (title, image, youtubeLink)
      - `title` : String
      - `image` : String
      - `youtubeLink` : String
- **Response Success Example:**
```json
{
    "showInfo": [
        {
            "talentId": "5b7cf7ae-4a83-4000-8b0c-2387333369aa",
            "performer": "AESPA",
            "showDate": "2024/09/11",
            "showStartTime": "19:00",
            "showEndTime": "20:00",
            "talentImage": "https://festino/47b43a0e-9dd6-4d26-bf4b-0cc8d69844a2-asepa.jpg",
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
            ],
            "isShowing": false
        },
        {
            "talentId": "b6558144-fe35-41cb-9f0d-3ea9bd4b2f03",
            "performer": "차은우",
            "showDate": "2024/09/11",
            "showStartTime": "20:00",
            "showEndTime": "21:00",
            "talentImage": "https://festino/d5557f98-8188-4553-a3dd-c7fe983ec64b-%EC%B0%A8%EC%9D%80%EC%9A%B0.png",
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
            ],
            "isShowing": false
        },
       "..."
    ],
    "success": true,
    "message": "연예인 타임 테이블 성공"
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "연예인 타임 테이블 실패",
    "boothInfo": null
}
```