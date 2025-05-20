# API Documentation

## Endpoints

### 1. Save Review
**\- 리뷰 저장**

- **Endpoint:** `/main/review`
- **Method:** `POST`
- **Request:** 
  - `rating` : Integer
  - `goodFunc` : String
  - `badFunc` : String
  - `reason` : String
  - `reuse` : String
  - `feedback` : String
  - `name` : String
  - `phoneNum` : String
  - `studentNum` : String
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
  - `data` : UUID (unique)
- **Response Example:**
- 성공
```json
{
    "success": true,
    "message": "리뷰 저장 성공",
    "data": "2e1b0d82-6f4c-4e81-9241-b255a9763a69"
}
```
- 실패
```json
{
    "success": false,
    "message": "리뷰 저장 실패",
    "data": null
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
      - `rating` : Integer
      - `goodFunc` : String
      - `badFunc` : String
      - `reason` : String
      - `reuse` : String
      - `feedback` : String
      - `name` : String
      - `phoneNum` : String
      - `studentNum` : String
- **Response Success Example:**
```json
{
    "success": true,
    "message": "리뷰 조회 성공",
    "data": {
        "reviewId": "e9d98b93-8e0d-4086-b341-412fee99272e",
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
}
```
- **Response failure Example:**
```json
{
    "success": false,
    "message": "리뷰 조회 실패",
    "data": null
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
      - `reviewId` : UUID (unique)
      - `rating` : Integer
      - `goodFunc` : String
      - `badFunc` : String
      - `reason` : String
      - `reuse` : String
      - `feedback` : String
      - `name` : String
      - `phoneNum` : String
      - `studentNum` : String
- **Response Success Example:**
```json
{
    "success": true,
    "message": "리뷰 전체 조회 성공",
    "data": [
        {
            "reviewId": "e9d98b93-8e0d-4086-b341-412fee99272e",
            "rating": 5,
            "goodFunc": "주문 기능",
            "badFunc": "공연 정보 안내",
            "reason": "공연 보고 싶은데 수업 있어서 못봤어요",
            "reuse": "네! 내년에도 사용하고 싶어요😊",
            "feedback": "만족스럽게 사용했습니다.",
            "name": "김태건",
            "phoneNum": "010-3240-2083",
            "studentNum": "2020156010"
        },
        {
            "reviewId": "2e1b0d82-6f4c-4e81-9241-b255a9763a69",
            "rating": 5,
            "goodFunc": "주문 기능",
            "badFunc": "공연 정보 안내",
            "reason": "공연 보고 싶은데 수업 있어서 못봤어요",
            "reuse": "네! 내년에도 사용하고 싶어요😊",
            "feedback": "test입니다.",
            "name": "김윤서",
            "phoneNum": "010-1234-1234",
            "studentNum": "2020156006"
        },
        ...
    ]
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "전체 리뷰 조회 실패",
    "data": null
}
```