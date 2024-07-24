# **API Documentation**


## **Endpoints**


### **1. Save Reservation**

- **예약 등록**
- **EndPoint:** `/main/reservation`
- **Method:** `POST`
- **Request:**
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
        "reservationId": "a013e2ce-e2dd-4088-a443-74b84387fa30",
        "personCount": 3,
        "boothId": "bcb6ddc2-1116-4729-a643-fa8f3bb5408f",
        "adminName": "컴퓨터공학부",
        "totalTeamCount": 0,
        "date": 0,
        "reservationNum": 4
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