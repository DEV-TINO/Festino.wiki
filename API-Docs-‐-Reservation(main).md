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
    - `reservationId`: UUID
    - `personCount`: Integer
    - `boothId`: UUID
    - `totalTeamCount`: Integer
- **Response Success Example:**

```json
{
    "reservationInfo": {
        "reservationId": "255863cc-bd42-48cf-ae7d-9a7ee933cc9e",
        "personCount": 4,
        "boothId": "12345678-1234-5678-1234-567812345678",
        "totalTeamCount": 2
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