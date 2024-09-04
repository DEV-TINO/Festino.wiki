# **API Documentation**

## **Endpoints**

### **1. Save Order**

- **주문 등록**
- **EndPoint:** `/main/order`
- **Method:** `POST`
- **Request Header:**
    - `X-CSRF-Token`
- **Request Body:**
    - `boothId`: UUID
    - `tableNum`: Integer
    - `userName`: String
    - `phoneNum`: String
    - `menuInfo`: List<MenuInfoDTO>
        - `menuName`: String
        - `menuPrice`: Integer
        - `menuCount`: Integer
    - `totalPrice`: Integer
    - `isCoupon`: Boolean
- **Response:**
    - `success`: Boolean
    - `message`: String
    - `orderId`: UUID
- **Response Success Example:**

```json
{
    "orderId": "24ce668a-f49d-4693-a48f-ba5452bf2328",
    "success": true,
    "message": "order success"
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

주문 실패시
```json
{
    "orderId": "00000000-0000-0000-000000000000",
    "success": false,
    "message": "order failure"
}
```

### **2. Get Order**

- **주문내역 조회**
- **EndPoint:** `/main/order`
- **Method:** `GET`
- **Request:**
    - `userName`: String
    - `phoneNum`: String
- **Response:**
    - `success`: Boolean
    - `message`: String
    - `bills`: List<ResponseOrderGetDTO>
        - `tableNum`: Integer
        - `createAt`: LocalDateTime
        - `date`: Integer
        - `orderNum`: Integer
        - `menuInfo`: List<MenuInfoDTO>
            - `menuName`: String
            - `menuPrice`: Integer
            - `menuCount`: Integer
        - `totalPrice`: Integer
- **Response Success Example:**
(createAt을 기준으로 내림차순 정렬된 상태)

```json
{
    "success": true,
    "bills": [
        {
            "tableNum": 5,
            "createAt": "2024-07-18T20:44:17.203351",
            "date": 0,
            "orderNum": 3,
            "menuInfo": [
                {
                    "menuName": "치즈닭꼬치",
                    "menuPrice": 1000,
                    "menuCount": 4
                },
                {
                    "menuName": "돈까스",
                    "menuPrice": 7000,
                    "menuCount": 1
                }
            ],
            "totalPrice": 11000
        }
    ],
    "message": "exist order history"
}

```

- **Response failure Example:**

```json
{
    "success": false,
    "bills": null,
    "message": "doesn't exist order history"
}
```