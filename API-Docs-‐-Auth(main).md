# **API Documentation**


## **Endpoints**


### **1. Create UUID**

- **고유 UUID 생성**
- **EndPoint:** `/main/auth/init`
- **Method:** `POST`
- **Response:**
    - `cookie`
        - name : `UUID`
    - `success`: Boolean
    - `message`: String
- **Response Success Example:**

```json
{
    "success": true,
    "message": "UUID generated and cookie set"
}
```

### **2. Create Token**

- **토큰 생성**
- **EndPoint:** `/main/auth/token`
- **Method:** `POST`
- **Response:**
    - `success`: Boolean
    - `message`: String
    - `header`
       - name : `X-CSRF-Token`
- **Response Success Example:**

```json
{
    "success": true,
    "message": "Token generated"
}

```

- **Response failure Example:**

```json
{
    "success": false,
    "message": "UUID is missing"
}
```