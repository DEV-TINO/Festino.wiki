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
  - `noticeInfo`: Notice (noticeId, title, writerName, imageUrl, content, isPin, updateAt) 
    - `noticeId`: UUID (unique)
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
        "noticeId": "4a9c0554-3c74-4d7b-a6d3-fdca1a5bfd3b",
        "title": "학과 별 배치표",
        "updateAt": "2024-07-20T07:19:12.520828",
        "writerName": "김태건",
        "imageUrl": "https://festino/bb60588c-b11e-4f6b-aec1-c3125a7686a8-notice.jpg",
        "content": "학과 별 배치표를 공지하니 확인하고 원하는 부스로 찾아가시길 바랍니다!",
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
### 2. Get Recent Notice
**\- 고정되어 있는 가장 최근 공지 조회**

- **EndPoint:** `/main/notice`
- **Method:** `GET`
- **Request:** 
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `noticeInfo` : 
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
        "noticeId": "4a9c0554-3c74-4d7b-a6d3-fdca1a5bfd3b",
        "title": "학과 별 배치표",
        "updateAt": "2024-07-20T07:19:12.520828",
        "writerName": "김태건",
        "imageUrl": "https://festino/bb60588c-b11e-4f6b-aec1-c3125a7686a8-notice.jpg",
        "content": "학과 별 배치표를 공지하니 확인하고 원하는 부스로 찾아가시길 바랍니다!",
        "isPin": true
    },
    "success": true,
    "message": "최근 공지 1개 성공"
}
```
- **Response failure Example:**
```json
{
    "success": false,
    "message": "최근 공지 1개 실패",
    "noticeInfo": null
}
```
### 3. Get All Notice
**\- 전체 공지 사항 조회**

- **EndPoint:** `/main/notice/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `noticeInfo`: Notice (noticeId, title, writerName, imageUrl, content, isPin, updateAt) 
    - `noticeId`: UUID (unique)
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
            "noticeId": "4a9c0554-3c74-4d7b-a6d3-fdca1a5bfd3b",
            "title": "학과 별 배치표",
            "writerName": "김태건",
            "updateAt": "2024-07-20T07:19:12.520828",
            "imageUrl": "https://festino/bb60588c-b11e-4f6b-aec1-c3125a7686a8-notice.jpg",
            "content": "학과 별 배치표를 공지하니 확인하고 원하는 부스로 찾아가시길 바랍니다!",
            "isPin": true
        },
        {
            "noticeId": "4c0fdc4d-4a3d-4ba7-acc3-0d5d46d7f6f1",
            "title": "제목",
            "writerName": "저자",
            "updateAt": "2024-07-14T09:51:26.246646",
            "imageUrl": "https://festino/d5557f98-8188-4553-a3dd-c7fe983ec64b-%EC%B0%A8%EC%9D%80%EC%9A%B0.png",
            "content": "hihihihihihihihihihihihihihihihihihihihihihihihihihihi",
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
