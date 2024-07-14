# API Documentation 
## Endpoints
### 1. Save Image
**\- 이미지 저장**

- **Endpoint:** `/admin/image`
- **Method:** `POST`
- **Request:** 
  - `file` : MultipartFile
- **Request Example:**

Header
```json
{
  "Content-Type": "multipart/form-data"
}
```

Body
```json
  "file": "MultipartFile"
```

- **Response:**
  - `success` : Boolean
  - `message` : String
  - `imageUrl` : String
- **Response Example:**
- Response Success Example
```json
{
    "success": true,
    "imageUrl": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/ceb6189a-f045-4a71-af5f-6a05ae5f7717-%EC%82%AC%EC%A7%84.jpg",
    "message": "이미지 저장 성공"
}
```
- Response Failure Example
```json
{
    "success": false,
    "imageUrl": null,
    "message": "이미지 저장 실패"
}
```

### 2. Save Image all
**\- 이미지 리스트 저장**

- **Endpoint:** `/admin/image/all`
- **Method:** `POST`
- **Request:** 
  - `files` : List\<MultipartFile\>
- **Request Example:**

Header
```json
{
  "Content-Type": "multipart/form-data"
}
```

Body
```json
  "files": [
    "MultipartFile",
    "MultipartFile",
    "MultipartFile"
]
```

- **Response:**
  - `success` : Boolean
  - `message` : String
  - `imageUrlList` : List\<String\>
- **Response Example:**
- Response Success Example
```json
{
    "imageUrlList": [
        "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/ceb6189a-f045-4a71-af5f-6a05ae5f7717-%EC%82%AC%EC%A7%84.jpg",
        "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/ceb6189a-f045-4a71-af5f-6a05ae5f7717-%EC%82%AC%EC%A7%84.jpg",
        "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/ceb6189a-f045-4a71-af5f-6a05ae5f7717-%EC%82%AC%EC%A7%84.jpg"
    ],
    "success": true,
    "message": "이미지 저장 성공"
}
```
- Response Failure Example
```json
{
    "success": false,
    "imageUrl": null,
    "message": "이미지 저장 실패"
}
```
