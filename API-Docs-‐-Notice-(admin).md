# API Documentation

## Endpoints

### 1.Get Notice
**\- 공지사항 조회**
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
- **Response Success Example:**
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
        "updateAt": "2024-06-26T14:01:46.129361"
    }
}
```
- **Response Fail Example:**
```json
{
    "success": false,
    "message": "공지사항 조회 시 DAO 검색 실패",
    "noticeInfo": null
}
```
### 2.Get All Notice
**\- 공지사항 전체 조회**
- **Endpoint:** `/admin/notice/all?page=`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `noticeInfo`
    - `noticeTotal` : Integer
    - `noticeList`: Notice (noticeId, title, writerName, imageUrl, content, isPin, createAt) 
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
        "noticeTotal": 21,
        "noticeList": [
            {
                "noticeId": "300a53c2-a278-4d91-800e-e9bfdf138b1a",
                "title": "제목",
                "writerName": "저자",
                "imageUrl": "image.png",
                "content": "내용",
                "isPin": true,
                "updateAt": "2024-07-14T09:51:26.246646"
            },
            {
                "noticeId": "b443cbb0-4a2b-4d8f-9853-c0a52f1d48ff",
                "title": "제목",
                "writerName": "저자",
                "imageUrl": "image.png",
                "content": "내용",
                "isPin": true,
                "updateAt": "2024-07-02T09:53:12.652825"
            },
            {
                "noticeId": "7a7b64ba-8e24-467d-8e22-cc70bf45906f",
                "title": "제목",
                "writerName": "총학생회 Wind",
                "imageUrl": "image.png",
                "content": "내용",
                "isPin": false,
                "updateAt": "2024-07-14T09:50:50.039787"
            },
            {
                "noticeId": "d0e09368-7efa-4ccd-b1b3-d9316d89a80b",
                "title": "제목",
                "writerName": "저자",
                "imageUrl": "image.png",
                "content": "내용",
                "isPin": false,
                "updateAt": "2024-07-02T09:48:57.471535"
            },
            {
                "noticeId": "e681e1ba-6791-4d09-af60-272ce556af75",
                "title": "제목",
                "writerName": "저자",
                "imageUrl": "image.png",
                "content": "내용",
                "isPin": false,
                "updateAt": "2024-06-28T18:02:40.253839"
            }
        ]
    },
    "success": true,
    "message": "공지사항 전체 조회 성공"
}
```
- **Response Fail Example:**
```json
{
    "success": false,
    "message": "공지사항 전체 조회 시 DAO 검색 실패",
    "noticeList": null
}
```
### 3.Save Notice
**\- 공지사항 저장**
- **Endpoint:** `/admin/notice`
- **Method:** `POST`
- **Request:**
    - `title`: String
    - `writerName`: String
    - `imageUrl`: String
    - `content`: String
    - `isPin`: Boolean
- **Request Example:**
```json
{
    "title" : "제목",
    "writerName" : "저자",
    "imageUrl" : "image.png",
    "content" : "내용내용dyd",
    "isPin" : false
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `noticeId`: UUID (unique)
- **Response Success Example:**
```json
{
    "success": true,
    "message": "공지사항 저장 성공",
    "noticeId": "b443cbb0-4a2b-4d8f-9853-c0a52f1d48ff"
}
```
- **Response Fail Example:**
```json
{
    "success": false,
    "message": "공지사항 저장 시 DAO 생성 실패",
    "noticeId": null
}
```
### 4.Update Notice
**\- 공지사항 수정**
- **Endpoint:** `/admin/notice`
- **Method:** `PUT`
- **Request:**
    - `noticeId`: UUID (unique)
    - `title`: String
    - `writerName`: String
    - `imageUrl`: String
    - `content`: String
    - `isPin`: Boolean
- **Request Example:**
```json
{
    "noticeId" : "b443cbb0-4a2b-4d8f-9853-c0a52f1d48ff",
    "title" : "제목",
    "writerName" : "저자",
    "imageUrl" : "image.png",
    "content" : "수정",
    "isPin" : true
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `noticeId`: UUID (unique)
- **Response Success Example:**
```json
{
    "noticeId": "b443cbb0-4a2b-4d8f-9853-c0a52f1d48ff",
    "success": true,
    "message": "공지사항 수정 성공"
}
```
- **Response Fail Example:**
```json
{
    "success": false,
    "message": "공지사항 수정 시 DAO 검색 실패",
    "noticeId": null
}
```
### 5.Update Notice Pin
**\- 공지사항 pin 수정**
- **Endpoint:** `/admin/notice/pin`
- **Method:** `PUT`
- **Request:**
    - `noticeId`: UUID (unique)
- **Request Example:**
```json
{
    "noticeId" : "b443cbb0-4a2b-4d8f-9853-c0a52f1d48ff"
}
```
- **Response:**
  - `pinInfo` (noticeId, isPin)
    - `noticeId`: UUID (unique)
    - `isPin`: Boolean
  - `success`: Boolean
  - `message`: String

- **Response Success Example:**
```json
{
    "success": true,
    "message": "공지사항 pin 수정 성공",
    "pinInfo": {
        "noticeId" : "b443cbb0-4a2b-4d8f-9853-c0a52f1d48ff",
        "isPin": false
    }
}
```
- **Response Fail Example:**
```json
{
    "success": false,
    "message": "공지사항 pin 수정 시 DAO 검색 실패",
    "noticeId": null
}
```
### 6.Update Notice
**\- 공지사항 삭제**
- **Endpoint:** `/admin/notice`
- **Method:** `DELETE`
- **Request:**
    - `noticeId`: UUID (unique)
- **Request Example:**
```json
{
    "noticeId" : "b443cbb0-4a2b-4d8f-9853-c0a52f1d48ff"
}
```
- **Response:**
  - `success`: Boolean
  - `message`: String
- **Response Success Example:**
```json
{
    "success": true,
    "message": "공지사항 삭제 성공"
}
```
- **Response Fail Example:**
```json
{
    "success": false,
    "message": "공지사항 삭제 시 DAO 검색 실패"
}
```