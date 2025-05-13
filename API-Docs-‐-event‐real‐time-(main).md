# API Documentation

## Endpoints

### 1. Get Real Time Question
**\- 실시간 문제 조회**

- **EndPoint:** `/main/event/real/time/question`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `responseRealTimeQuestionGetTD` (realTimeQuestionId, question)
      - `realTimeQuestionId`: UUID (unique)
      - `question`: String
- **Response Success Example:**
```json
{
    "success": true,
    "message": "문제 조회 성공",
    "responseRealTimeQuestionGetDTO": {
        "realTimeQuestionId": "f007e0b4-261f-4843-8ed7-2ac32fccda85",
        "question": "민나 나니가스키?"
    }
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "문제 조회 실패",
    "responseRealTimeQuestionDTO": null
}
```
### 2. Get real time participant
**\- 참여 여부 조회**

- **EndPoint:** `/main/event/real/time/participated/mainUserId/{mainUserId}/realTimeQuestionId/{realTimeQuestionId}`
- **Method:** `GET`
- **Request:** None
- **Response:** None
- **Response Success Example:**
```json
{
    "success": true,
    "message": "이미 실시간 이벤트에 참여한 사람입니다."
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "실시간 이벤트에 참여하지 않은 사람입니다.",
}
```
### 3. Get next real time question
**\- 다음 문제 시간 조회 조회**
- **EndPoint:** `/main/event/real/time/next/question`
- **Method:** `GET`
- **Request:** : None
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `boothInfo` (startTime, endTime)
      - `startTime`: LocalDateTime
      - `endTime`: LocalDateTime
- **Response Success Example:**
```json
{
    "success": true,
    "responseRealTimeQuestionNextTimeGetDTO": {
        "startTime": "2025-05-13T00:01:00",
        "endTime": "2025-05-13T23:59:00"
    },
    "message": "문제 시간 조회 성공"
}
```
- **Response Failure Example:**
```json
{
    "responseRealTimeQuestionNextTimeGetDTO": null,
    "success": false,
    "message": "문제 시간 조회 실패"
}
```
### 4. Save RealTime Question
**\- 실시간 문제 등록**
- **EndPoint:** `/main/event/real/time/question`
- **Method:** `POST`
- **Request:** 
    - `mainUserId` : UUID
    - `question` : String
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `realTimeId` : UUID
- **Response Success Example:**
```json
{
    "success": true,
    "message": "실시간 문제 저장 성공",
    "realTimeId": "ab660d15-25cb-4da9-95b1-abbeb255cc06"
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "실시간 문제 저장 실패",
    "realTimeId": null
}
```
### 5. Save RealTime Answer
**\- 실시간 문제 정답 저장**
- **EndPoint:** `/main/event/real/time/answer`
- **Method:** `POST`
- **Request:** : 
    - `realTimeQuestionId` : UUID
    - `mainUserId` : UUID
    - `answer` : String
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `realTimeParticipantId` : UUID
- **Response Success Example:**
```json
{
    "success": true,
    "message": "실시간 문제 답변 저장 성공",
    "realTimeParticipantId": "ea84483f-7806-4a8b-bee1-6e5fdf2c57ea"
}
```
- **Response Failure Example:**
```json
{
    "realTimeParticipantId": null,
    "success": false,
    "message": "실시간 문제 답변 저장 실패"
}
```