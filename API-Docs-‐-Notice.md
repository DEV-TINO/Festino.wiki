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

```
