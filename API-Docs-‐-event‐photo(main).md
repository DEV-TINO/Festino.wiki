###  1. 사진 게시물 전체 조회

- **URL**: `/main/event/photo/all/{type}/user/{mainUserId}`
- **Method**: `GET`
- **인증**: ❌ 없음
- **PathVariable**
    - `type`: `new` | `heart` (정렬 방식)
    - `mainUserId`: UUID
- **Response (200 OK)**:

```json
{
    "success": true,
    "message": "사진 게시물 조회 성공",
    "photoInfo": {
        "photoTotalCount": 4,
        "photoList": [
            {
                "photoId": "64bc4be6-0206-4d97-9e24-155003b0a688",
                "mainUserName": "이*민",
                "imageUrl": "test1.png",
                "heartCount": 1,
                "createAt": "2025-05-16T19:54:01.896492",
                "heart": true
            },
            {
                "photoId": "1222648d-87f6-4e26-af59-0142a610fd9b",
                "mainUserName": "이*민",
                "imageUrl": "test.png",
                "heartCount": 0,
                "createAt": "2025-05-16T19:53:45.542137",
                "heart": false
            }...
        ]
    }
}

```

---

###  2. 특정 유저의 사진 게시물 전체 조회

- **URL**: `/main/event/photo/my/{type}/user/{mainUserId}`
- **Method**: `GET`
- **인증**: ✅ 필요 (`access-token`, `refresh-token` 헤더)
- **PathVariable**:
    - `type`: `new` | `heart`
    - `mainUserId`: UUID
- **Response (200 OK)**:

```json
{
    "success": true,
    "message": "사진 게시물 조회 성공",
    "photoInfo": {
        "photoTotalCount": 4,
        "photoList": [
            {
                "photoId": "64bc4be6-0206-4d97-9e24-155003b0a688",
                "mainUserName": "이*민",
                "imageUrl": "test1.png",
                "heartCount": 1,
                "createAt": "2025-05-16T19:54:01.896492",
                "heart": true
            },
            {
                "photoId": "1222648d-87f6-4e26-af59-0142a610fd9b",
                "mainUserName": "이*민",
                "imageUrl": "test.png",
                "heartCount": 0,
                "createAt": "2025-05-16T19:53:45.542137",
                "heart": false
            }...
        ]
    }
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