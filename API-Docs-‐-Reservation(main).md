# **API Documentation**


## **Endpoints**


### **1. Save Reservation**

- **예약 등록**
- **EndPoint:** `/main/reservation`
- **Method:** `POST`
- **Request Header:**
    - `X-CSRF-Token`
- **Request Body:**
    - `userName`: String
    - `phoneNum`: String
    - `personCount`: Integer
    - `boothId`: UUID
- **Response:**
    - `success`: Boolean
    - `message`: String
    - `reservationId`: UUID
- **Response Success Example:**

```json
{
    "reservationId": "255863cc-bd42-48cf-ae7d-9a7ee933cc9e",
    "success": true,
    "message": "reservation success"
}
```

- **Response failure Example:**

처리율 제한시 (429)
```json
{
    "success": false,
    "message": "Too many requests, please try again later"
}
```

토큰 검증 실패시 (400)
```json
{
    "success": false,
    "message": "Token is missing"
}
```

예약 실패시
```json
{
    "reservationId": "00000000-0000-0000-000000000000",
    "success": false,
    "message": "already reservation exist"
}
```

### **2. Get Reservation**

- **예약 조회**
- **EndPoint:** `/main/reservation`
- **Method:** `GET`
- **Request:**
    - `userName`: String
    - `phoneNum`: String
- **Response:**
    - `success`: Boolean
    - `message`: String
    - `reservationInfo`: Reservation
      - `reservationId`: UUID
      - `personCount`: Integer
      - `boothId`: UUID
      - `adminName`: String
      - `totalTeamCount`: Integer
      - `date`: Integer
      - `reservationNum`: Integer
      - `reservationType`: String
- **Response Success Example:**

```json
{
    "reservationInfo": {
        "reservationId": "a8095d6b-f14f-4b26-8add-ab968babf18e",
        "personCount": 3,
        "boothId": "a1084779-1d3b-4846-8bf7-64f2731f6bbb",
        "adminName": "생명화학공학과",
        "totalTeamCount": 1,
        "date": 0,
        "reservationNum": 1,
        "reservationType": "RESERVE"
    },
    "success": true,
    "message": "exist reservation history"
}

```

- **Response failure Example:**

```json
{
    "reservationInfo": null,
    "success": false,
    "message": "doesn't exist reservation history"
}
```

### **3. Check PhoneNum Duplicate**

- **전화번호 중복 확인**
- **EndPoint:** `/main/reservation/duplication`
- **Method:** `GET`
- **Request:**
    - `phoneNum`: String
- **Response:**
    - `success`: Boolean
    - `message`: String
    - `adminName`: String
- **Response Success Example:**

```json
{
    "adminName": "컴퓨터공학부",
    "success": true,
    "message": "exist phone number"
}

```

- **Response failure Example:**

```json
{
    "adminName": null,
    "success": false,
    "message": "doesn't exist phone number"
}
```