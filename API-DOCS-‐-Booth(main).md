# API Documentation

## Endpoints

### 1. Get Day Booth
**\- 주간 부스 디테일 조회**

- **EndPoint:** `/main/booth/day/{boothId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `boothId`: UUID
  - `boothName`: String
  - `adminCategory` : String
  - `adminName` : String
  - `openTime` : String
  - `closeTime` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `location` : String
  - `isOpen` : Boolean
- **Response Success Example:**
```json
{
    "success" : true,
    "message" : "주간 부스 저장 성공",
    "boothId" : , "d73c93e5-a7c3-490c-b558-5a9423d848e9"
    "boothName" : "산탁구 화이팅",
    "adminCategory" : "주간 부스",
    "adminName" : "산탁구 회장"
    "openTime" : "10:00",
    "closeTime" : "17:00",
    "boothIntro" : "탁구 치는 동아리입니다.",
    "boothImage" : "sdkljfl",
    "location" : "jilsdfjlks",
    "isOpen" : true
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "주간 부스 저장 시 DAO 저장 실패"
}
```
### 2. Get Night Booth
**\- 야간 부스 디테일 조회**

- **EndPoint:** `/main/booth/night/{boothId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `boothId`: UUID
  - `boothName`: String
  - `adminCategory` : String
  - `adminName` : String
  - `openTime` : String
  - `closeTime` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `location` : String
  - `isOpen` : Boolean
  - `totalTeam` : Integer
  - `menuInfo` : [
{
    `main` : [String],
    `sub` : [String]
  }
]
- **Response Success Example:**
```json
{
    "success" : true,
    "message" : "야간 부스 저장 성공",
    "boothId" : , "d73c93e5-a7c3-490c-b558-5a9423d848e9"
    "boothName" : "소공 화이팅",
    "adminCategory" : "야간 부스",
    "adminName" : "소공 회장"
    "openTime" : "17:00",
    "closeTime" : "24:00",
    "boothIntro" : "코딩하는 학과입니다.",
    "boothImage" : "sdkljfl",
    "location" : "jilsdfjlks",
    "isOpen" : true
    "totalTeam" : 7
    "menuInfo" : [
{
    "main" : ["매콤닭꼬치"],
    "sub" : ["추억의 달고나"]
    }
  ]
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "야간 부스 저장 시 DAO 저장 실패"
}
```
### 3. Get Food Booth
**\- 푸드트럭 부스 디테일 조회**
- **EndPoint:** `/main/booth/food/{boothId}`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `boothId`: UUID
  - `boothName`: String
  - `adminCategory` : String
  - `adminName` : String
  - `openTime` : String
  - `closeTime` : String
  - `boothIntro` : String
  - `boothImage` : String
  - `location` : String
  - `isOpen` : Boolean
- **Response Success Example:**
```json
{
    "success" : true,
    "message" : "푸드트럭 부스 저장 성공",
    "boothId" : , "d73c93e5-a7c3-490c-b558-5a9423d848e9"
    "boothName" : "타코야끼 집 화이팅",
    "adminCategory" : "푸드트럭 부스",
    "adminName" : "유수현 바보"
    "openTime" : "10:00",
    "closeTime" : "20:00",
    "boothIntro" : "타코야끼 파는 집입니다.",
    "boothImage" : "sdkljfl",
    "location" : "jilsdfjlks",
    "isOpen" : true
}
```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "푸드트럭 부스 저장 시 DAO 저장 실패"
}
```
### 4. Get All Booth
**\- 부스 전체 조회**
- **EndPoint:** `/main/booth/all`
- **Method:** `GET`
- **Request:** None
- **Response:**
  - `success`: Boolean
  - `message`: String
  - `boothId`: UUID
  - `boothName`: String
  - `adminCategory`: String
  - `adminName`: String
  - `openTime`: String
  - `closeTime`: String
  - `boothIntro`: String
  - `boothImage`: String
  - `location`: String
  - `isOpen`: Boolean
- **Response Success Example:**
```json
{
      "success" : true
      "message" : "DAO 저장 성공"
      "dayBoothList" : [
	  {
		"boothId": "d73c93e5-a7c3-490c-b558-5a9423d848e9",
                "boothName": "산탁구",
                "adminCategory": "주간 부스",
                "adminName": "산탁구 회장",
           	"openTime": "10:00",
           	"closeTime": "17:00",
           	"boothIntro": "탁구 치는 동아리",
           	"boothImage": "sdfsdfd",
       		"location": "sdf",
            	"isOpen": true
	  },
	  {
		"boothId": "d73c93e5-a7c3-490c-b558-5a9423d848e9",
                "boothName": "간지",
                "adminCategory": "주간 부스",
                "adminName": "간지 회장",
           	"openTime": "10:00",
           	"closeTime": "17:00",
           	"boothIntro": "춤 추는 동아리",
           	"boothImage": "sdfsdfd",
       		"location": "sdf",
            	"isOpen": true
	  }
          "..."
  ]
       "nightBoothList" : [
	  {
		"boothId": "d73c93e5-a7c3-490c-b558-5a9423d848e9",
                "boothName": "소공",
                "adminCategory": "야간 부스",
                "adminName": "소공 회장",
           	"openTime": "17:00",
           	"closeTime": "24:00",
           	"boothIntro": "코딩하는 동아리",
           	"boothImage": "sdfsdfd",
       		"location": "sdf",
            	"isOpen": true
	  },
	  {
		"boothId": "d73c93e5-a7c3-490c-b558-5a9423d848e9",
        	"boothName": "디자인",
        	"adminCategory": "야간 부스",
                "adminName": "디자인 회장",
        	"openTime": "17:00",
        	"closeTime": "24:00",
        	"boothIntro": "디자인 하는 동아리",
        	"boothImage": "sdfsdfd",
       		"location": "sdf",
        	"isOpen": true
	  }
	"..."
  ]
  "..."
}

```
- **Response failure Example:**
```json
{
    "success" : false,
    "message" : "부스 저장 시 DAO 저장 실패"
}
```