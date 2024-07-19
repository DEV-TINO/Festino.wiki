# API Documentation

## Endpoints

### 1. Get Menus
**\- 부스 별 전체 메뉴 조회**

- **EndPoint:** `/main/menu/all/booth/{boothId}`
- **Method:** `GET`
- **Request:** 
  - `boothId`: UUID
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `menuId`: UUID
  - `menuName`: String
  - `menuDescription` : String
  - `menuImage` : String
  - `menuPrice` : Integer
  - `isSoldOut` : Boolean
  - `menuType` : MenuType
- **Response Success Example:**
```json
{
    "MenuInfo": [
        {
            "menuId": "ba4baffc-16bc-4642-aff4-0c1b0c9300ab",
            "menuName": "탕후루",
            "menuDescription": "선배 혹시 탕후루도 같이?",
            "menuImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/6724a695-d84e-4725-a89e-2e549e7c613d-tanghulu.jpeg",
            "menuPrice": 4000,
            "isSoldOut": false,
            "menuType": 0
        },
        {
            "menuId": "0cc2e165-503e-4fed-aa60-44c9d9d2ea1d",
            "menuName": "먹태",
            "menuDescription": "건어물의 끝판왕 먹태",
            "menuImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/150852b1-1054-4acc-a6b9-2c9db23132fb-muktae.jpeg",
            "menuPrice": 10000,
            "isSoldOut": false,
            "menuType": 1
        },
       "..."
    ],
    "success": true,
    "message": "메뉴 저장 성공"
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "메뉴 저장 시 DAO 저장 실패",
    "boothInfo": null
}
```