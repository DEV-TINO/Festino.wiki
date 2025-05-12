###  1. 사진 게시물 전체 조회

- **URL**: `/main/event/photo/all/{type}`
- **Method**: `GET`
- **인증**: ❌ 없음
- **PathVariable**
    - `type`: `new` | `heart` (정렬 방식)
- **Response (200 OK)**:

```json
{
  "success": true,
  "message": "사진 게시물 조회 성공",
  "photoInfo": [
    {
      "photoId": "UUID",
      "mainUserId": "UUID",
      "imageUrl": "https://...",
      ...
    }
  ]
}

```

---

###  2. 특정 유저의 사진 게시물 전체 조회

- **URL**: `/main/event/photo/all/{type}/user/{mainUserId}`
- **Method**: `GET`
- **인증**: ❌ 없음
- **PathVariable**:
    - `type`: `new` | `heart`
    - `mainUserId`: UUID
- **Response (200 OK)**:

```json
{
  "success": true,
  "message": "사진 게시물 조회 성공",
  "photoInfo": [
    {
      "photoId": "UUID",
      "mainUserId": "UUID",
      "imageUrl": "https://...",
      ...
    }
  ]
}

```

---

###  3. 사진 게시물 등록

- **URL**: `/main/event/photo`
- **Method**: `POST`
- **인증**: ✅ 필요 (`access-token`, `refresh-token` 헤더)
- **RequestBody**:

```json
{
  "mainUserId": "UUID",
  "imageUrl": "https://..."
}

```

- **Response (200 OK)**:

```json
{
  "success": true,
  "message": "사진 게시물 저장 성공",
  "reviewId": "UUID"
}

```

---

###  4. 사진 게시물 삭제

- **URL**: `/main/event/photo`
- **Method**: `DELETE`
- **인증**: ✅ 필요 (`access-token`, `refresh-token` 헤더)
- **RequestBody**:

```json
{
  "photoId": "UUID",
  "mainUserId": "UUID"
}

```

- **Response (200 OK)**:

```json
{
  "success": true,
  "message": "사진 게시물 삭제 성공"
}

```