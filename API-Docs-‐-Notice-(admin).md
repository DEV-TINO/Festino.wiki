# API Documentation

## Endpoints

### 1.Get Notice
**\- 공지사항 조회**
- **Endpoint:** `/admin/notice/{noticeId}`
- **Method:** `GET`
- **Request:** 
  - `noticeId`: UUID (unique)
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
        "writerName": "개발진",
        "imageUrl": "https://festino/bb60588c-b11e-4f6b-aec1-c3125a7686a8-notice.jpg",
        "content": "학과 별 배치표를 공지하니 확인하고 원하는 부스로 찾아가시길 바랍니다.",
        "isPin": true,
        "updateAt": "2024-07-20T07:15:40.200905"
    },
    "success": true,
    "message": "공지사항 조회 성공"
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
    - `noticeList`: Notice (noticeId, title, writerName, imageUrl, content, isPin, updateAt) 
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
        "noticeTotal": 7,
        "noticeList": [
            {
                "noticeId": "4a9c0554-3c74-4d7b-a6d3-fdca1a5bfd3b",
                "title": "학과 별 배치표",
                "writerName": "개발진",
                "imageUrl": "https://festino/bb60588c-b11e-4f6b-aec1-c3125a7686a8-notice.jpg",
                "content": "학과 별 배치표를 공지하니 확인하고 원하는 부스로 찾아가시길 바랍니다.",
                "isPin": true,
                "updateAt": "2024-07-20T07:15:40.200905"
            },
            {
                "noticeId": "7a7b64ba-8e24-467d-8e22-cc70bf45906f",
                "title": "제목",
                "writerName": "총학생회 Wind",
                "imageUrl": "https://festino/d5557f98-8188-4553-a3dd-c7fe983ec64b-%EC%B0%A8%EC%9D%80%EC%9A%B0.png",
                "content": "내ㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐㅐ용ㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇㅇ",
                "isPin": false,
                "updateAt": "2024-07-14T09:50:50.039787"
            },
           "..."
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
    "title" : "학과 별 배치표",
    "writerName" : "김태건",
    "imageUrl" : "https://festino/bb60588c-b11e-4f6b-aec1-c3125a7686a8-notice.jpg",
    "content" : "학과 별 배치표를 공지하니 확인하고 원하는 부스로 찾아가시길 바랍니다.",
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
    "success": true,
    "message": "공지사항 저장 성공",
    "noticeId": "4a9c0554-3c74-4d7b-a6d3-fdca1a5bfd3b"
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
    "noticeId" : "4a9c0554-3c74-4d7b-a6d3-fdca1a5bfd3b",
    "title" : "학과 별 배치표",
    "writerName" : "김태건",
    "imageUrl" : "https://festino/bb60588c-b11e-4f6b-aec1-c3125a7686a8-notice.jpg",
    "content" : "학과 별 배치표를 공지하니 확인하고 원하는 부스로 찾아가시길 바랍니다!",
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
    "success": true,
    "message": "공지사항 수정 성공",
    "noticeId": "4a9c0554-3c74-4d7b-a6d3-fdca1a5bfd3b"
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
    "noticeId" : "b443cbb0-4a2b-4d8f-9853-c0a52f1d48ff",
    "isPin" : true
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