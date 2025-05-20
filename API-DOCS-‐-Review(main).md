# API Documentation

## Endpoints

### 1. Save Review
**\- 리뷰 저장**

- **Endpoint:** `/main/review`
- **Method:** `POST`
- **Request:** 
  - `rating` : Integer
  - `goodFunc` : String
  - `goodFunc` : String
  - `goodFunc` : String
- **Request Example:**
```json
{
  "rating": 5,
  "goodFunc": "주문 기능",
  "badFunc": "공연 정보 안내",
  "reason": "공연 보고 싶은데 수업 있어서 못봤어요",
  "reuse": "네! 내년에도 사용하고 싶어요😊",
  "feedback": "만족스럽게 사용했습니다.",
  "name": "김태건",
  "phoneNum": "010-3240-2083",
  "studentNum": "2020156010"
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