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
  - `clubId`: UUID
  - `performer`: String
  - `showDate` : String
  - `showStartTime` : String
  - `showEndTime` : String
  - `clubImage` : String
  - `clubDescription` : String
  - `instagram` : String
  - `isShowing` : Boolean
- **Response Success Example:**
```json
{
    "showInfo": [
        {
            "clubId": "f6b39ea6-29d3-41f3-8f5d-78d156b5f861",
            "performer": "소리새",
            "showDate": "2024/07/03",
            "showStartTime": "10:00",
            "showEndTime": "19:30",
            "clubImage": "clubImage.png",
            "clubDescription": null,
            "instagram": "@taegeon891",
            "isShowing": false
        },
        {
            "clubId": "00000000-0000-0000-0000-000000000000",
            "performer": "간지",
            "showDate": "2024/09/11",
            "showStartTime": "10:00",
            "showEndTime": "19:30",
            "clubImage": "clubImage.png",
            "clubDescription": "춤 장인들",
            "instagram": "@taegeon891",
            "isShowing": false
        },
       "..."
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
  - `talentId`: UUID
  - `performer`: String
  - `showDate` : String
  - `showStartTime` : String
  - `showEndTime` : String
  - `talentImage` : String
  - `musicList`: List
    - `title`: String
    - `image`: String
    - `youtubeLink`: String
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
            "talentImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/47b43a0e-9dd6-4d26-bf4b-0cc8d69844a2-asepa.jpg",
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
            "performer": "AESPA",
            "showDate": "2024/09/11",
            "showStartTime": "20:00",
            "showEndTime": "21:00",
            "talentImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/47b43a0e-9dd6-4d26-bf4b-0cc8d69844a2-asepa.jpg",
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