# API Documentation

## Endpoints

### 1.Get Notice
- **Endpoint:** `/admin/notice/{noticeId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `noticeInfo`: Notice (noticeId, title, writerName, imageUrl., content, isPin, createAt) 
    - `noticeId`: UUID (unique)
    - `title`: String
    - `writerName`: String
    - `imageUrl`: String
    - `content`: String
    - `isPin`: Boolean
    - `updateAt`: LocalDateTime
- **Response Example:**
```json
{
    "success": true,
    "message": "공지사항 조회 성공",
    "noticeInfo": {
        "noticeId": "30905ac5-91ae-47c8-ab10-287f684111c4",
        "title": "제목",
        "writerName": "저자",
        "imageUrl": "image.png",
        "content": "내용내용용용용",
        "isPin": true,
        "createAt": "2024-06-26T14:01:46.129361"
    }
}
```
### 2.Get All Notice
- **Endpoint:** `/admin/notice/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `noticeList`: Notice (noticeId, title, writerName, imageUrl, content, isPin, createAt) 
    - `noticeId`: UUID (unique)
    - `title`: String
    - `writerName`: String
    - `imageUrl`: String
    - `content`: String
    - `isPin`: Boolean
    - `updateAt`: LocalDateTime
- **Response Example:**
```json
{
    "success": true,
    "message": "공지사항 전체 조회 성공",
    "noticeList": [
        {
            "noticeId": "e681e1ba-6791-4d09-af60-272ce556af75",
            "title": "제목",
            "writerName": "저자",
            "imageUrl": "image.png",
            "content": "수정",
            "isPin": false,
            "updateAt": "2024-06-28T18:02:40.253839"
        },
        {
            "noticeId": "30905ac5-91ae-47c8-ab10-287f684111c4",
            "title": "제목",
            "writerName": "저자",
            "imageUrl": "image.png",
            "content": "내용내용용용용",
            "isPin": true,
            "updateAt": "2024-06-26T14:01:46.129361"
        }
    ]
}
```