### 1. 사진 좋아요 등록

- **URL**: `/main/event/photo/heart`
- **Method**: `POST`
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
  "message": "사진 게시물 좋아요 저장 성공",
  "photoHeartId": "UUID"
}

```

---

### 2. 사진 좋아요 삭제

- **URL**: `/main/event/photo/heart`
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
  "message": "사진 게시물 좋아요 삭제 성공",
  "photoHeartId": "UUID"
}

```