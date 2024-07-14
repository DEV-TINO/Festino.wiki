# **API Documentation**

## **Endpoints**

### **1. Save Order**

- **주문 등록**
- **EndPoint:** `/main/order`
- **Method:** `POST`
- **Request:**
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
        - `menuInfo`: List<MenuInfoDTO>
            - `menuName`: String
            - `menuPrice`: Integer
            - `menuCount`: Integer
        - `totalPrice`: Integer
- **Response Success Example:**
(createAt을 기준으로 내림차순 정렬된 상태)

```json
{
    "boothId": "3a44d49f-44c0-4939-b7e8-440544eb47b2",
    "tableNum": 5,
    "userName": "이승민",
    "phoneNum": "01022221111",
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
    "totalPrice": 11000,
    "isCoupon": false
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