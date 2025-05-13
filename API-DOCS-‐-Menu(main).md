# API Documentation

## Endpoints

### 1. Get Menus
**\- 카테고리 별 부스 전체 메뉴 조회** menuType [all(default), main, sub, callservice]
- **EndPoint:** `/main/menu/all/booth/{boothId}?menuType=`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `menuId`: UUID
  - `menuName`: String
  - `menuDescription` : String
  - `menuImage` : String
  - `menuPrice` : Integer
  - `isSoldOut` : Boolean
  - `menuType` : MenuType (0 : MAIN, 1 : SUB, 2 : CALLSERVICE
- **Response Success Example:**
```json
{
    "menuList": [
        {
            "menuId": "b84f1649-4550-41d7-b92c-dc2030442efb",
            "menuName": "보쌈 & 막국수 세트",
            "menuDescription": "보쌈과 막국수 세트",
            "menuImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/853daaa2-59cb-4dff-886e-e7d032056a87-%E1%84%89%E1%85%A6%E1%84%90%E1%85%B3.png",
            "menuPrice": 20000,
            "isSoldOut": true,
            "menuType": 0（0, 1, 2)
        },
        {
            "menuId": "e9413c19-3405-417c-bb36-8b6bc032d914",
            "menuName": "강할머니 보쌈",
            "menuDescription": "강할머니 보쌈",
            "menuImage": "https://tuk-planet.s3.ap-northeast-2.amazonaws.com/festino/c1c555b0-9456-4107-93ad-2f2784be93f3-%E1%84%87%E1%85%A9%E1%84%8A%E1%85%A1%E1%86%B7.png",
            "menuPrice": 15000,
            "isSoldOut": false,
            "menuType": 0 (0, 1, 2)
        },
        ...
    "success": true,
    "message": "메뉴 조회 성공"
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "메뉴 조회 실패",
    "boothInfo": null
}
```