# API Documentation

## Endpoints

### 1. Save Review
**\- 리뷰 저장**

- **Endpoint:** `/main/review`
- **Method:** `POST`
- **Request:** 
  - `content` : String
  - `email` : String
- **Request Example:**
```json
{
    "content" : "확실한 건 건강해지고 있다는 거죠",
    "email" : "123@naver.com"
}
```
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `reviewId` : UUID (unique)
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "리뷰 저장 성공",
    "reviewId": "bfefbfb3-2cc1-433d-b7b6-ee44230014f9"
}
```
- 실패
```json
{
    "success": false,
    "message": "리뷰 저장 실패",
    "reviewId": null
}
```
### 2. Get Review
**\- 리뷰 조회**

- **EndPoint:** `/main/review/{reviewId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `reviewInfo` (reviewId, content, email)
      - `reviewId` : UUID (unique)
      - `content` : String
      - `email` : String
- **Response Success Example:**
```json
{
    "reviewInfo": {
        "reviewId": "b61fb501-91d3-4e59-bccf-ac451bd3eda9",
        "content": "확실한 건 건강해지고 있다는 거죠",
        "email": "123@naver.com"
    },
    "success": true,
    "message": "리뷰 조회 성공"
}
```
- **Response failure Example:**
```json
{
    "success": false,
    "message": "리뷰 조회 실패",
    "reviewInfo": null
}
```
### 3. Get All Review
**\- 리뷰 전체 조회**
- **EndPoint:** `/main/review/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `reviewList`: (reivewId, content, email)
    - `reviewId`: UUID
    - `content` : String
    - `email` : String
- **Response Success Example:**
```json
{
    "reviewList": [
        {
            "reviewId": "effbb9f5-01f3-4c5f-b96a-815d65e52d62",
            "content": "와 이게 컴공?",
            "email": "g7193g@naver.com"
        },
        {
            "reviewId": "b61fb501-91d3-4e59-bccf-ac451bd3eda9",
            "content": "확실한 건 건강해지고 있다는 거죠",
            "email": "123@naver.com"
        }
    ],
    "success": true,
    "message": "전체 리뷰 조회 성공"
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "전체 리뷰 조회 실패",
    "reviewList": null
}
```