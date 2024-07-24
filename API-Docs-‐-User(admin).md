# API Documentation 
## Endpoints
### 1. Login
**\- 로그인**

- **Endpoint:** `/admin/user/login`
- **Method:** `POST`
- **Request:** 
  - `adminId` : String
  - `passWord` : String
- **Request Example:**

Body
```json
{
    "adminId": "test",
    "passWord": "testtest"
}
```

- **Response:**
  - `success` : Boolean
  - `message` : String
- **Response Example:**
- Response Success Example
```json
{
    "success": true,
    "message": "user login success"
}
```
- Response Failure Example
```json
{
    "success": false,
    "message": "user login failure"
}
```

### 2. Validation Check
**\- 유저 권한 확인**

- **Endpoint:** `/admin/user/role`
- **Method:** `POST`
- **Response:**
  - `success` : Boolean
  - `message` : String
  - `role` : Boolean
- **Response Example:**
- Response Success Example (ADMIN일 경우 role = true, MEMBER일 경우 role = false)
```json
{
    "role": true,
    "success": true,
    "message": "user exist"
}
```
- Response Failure Example
```json
{
    "role": null,
    "success": false,
    "message": "doesn't user exist"
}
```

### 3. Logout
**\- 로그아웃**

- **Endpoint:** `/admin/user/logout`
- **Method:** `POST`

- **Response:**
  - `success` : Boolean
  - `message` : String
- **Response Example:**
- Response Success Example
```json
{
    "success": true,
    "message": "logout success"
}
```
- Response Failure Example
```json
{
    "success": false,
    "message": "logout failure"
}
```
### 4. GetBoothIdByUser

**\- 유저 전체 조회**

- **Endpoint:** `/admin/user/booth`
- **Method:** `GET`
- **Response:**
    - `success` : Boolean
    - `message` : String
    - `boothId` : UUID
- **Response Example:**
- Response Success Example

```json
{
    "success": true,
    "message": "search success",
    "boohtId": "12345678-1234-1234-1234-123456789123"
}
```

- Response Failure Example

```json
{
    "success": false,
    "message": "search failure",
    "boohtId": "00000000-0000-0000-0000-000000000000"
}
```