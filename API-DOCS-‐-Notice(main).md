# API Documentation

## Endpoints

### 1. Get Notice
**\- 특정 공지 사항 조회**

- **EndPoint:** `/main/notice/{noticeId}`
- **Method:** `GET`
- **Request:** 
  - `noticeId` : UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `noticeId`: UUID
  - `title`: String
  - `writerName`: String
  - `imageUrl`: String
  - `content`: String
  - `isPin`: Boolean
  - `updateAt`: LocalDateTime 
- **Response Success Example:**
```json
{
    "noticeInfo": {
        "noticeId": "0564f9a8-782d-4bcb-85bf-95f3636a64ba",
        "title": "제목",
        "updateAt": "2024-06-25T18:38:25.028651",
        "writerName": "저자",
        "imageUrl": "image.png",
        "content": "내용내용",
        "isPin": true
    },
    "success": true,
    "message": "공지 저장 성공"
}
```
- **Response failure Example:**
```json
{
    "success": false,
    "message": "공지 저장 시 DAO 저장 실패",
    "noticeInfo": null
}
```
### 2. Get All Notice
**\- 전체 공지 사항 조회**

- **EndPoint:** `/main/notice/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `noticeId`: UUID
  - `title`: String
  - `writerName`: String
  - `imageUrl`: String
  - `content`: String
  - `isPin`: Boolean
  - `updateAt`: LocalDateTime
- **Response Success Example:** 
```json
{
    "success": true,
    "message": "전체 공지 저장 성공",
    "noticesInfo": [
        {
            "noticeId": "b443cbb0-4a2b-4d8f-9853-c0a52f1d48ff",
            "title": "제목",
            "writerName": "저자",
            "updateAt": "2024-07-02T09:53:12.652825",
            "imageUrl": "image.png",
            "content": "hihi",
            "isPin": true
        },
        {
            "noticeId": "e681e1ba-6791-4d09-af60-272ce556af75",
            "title": "제목",
            "writerName": "저자",
            "updateAt": "2024-06-28T18:02:40.253839",
            "imageUrl": "image.png",
            "content": "수정",
            "isPin": false
        },
       "..."
    ]
}
```
- **Response failure Example:**
```json
{
    "success": false,
    "message": "전체 공지 저장 시 DAO 저장 실패",
    "noticeInfo": null
}
```
