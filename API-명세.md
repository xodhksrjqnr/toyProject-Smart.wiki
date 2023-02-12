## Category

| API               | Descriptions            |
|-------------------|----------------|
| **GET** /category |카테고리 전체 조회|

### 카테고리 전체 조회 GET /category
- 유효한 전체 카테고리 정보를 조회합니다.

#### Request Header
| Header | Description | Mandatory |
|--------|-------------|-----------|
| -      | -           | -         |

#### Request Parameters
|Parameter|Type|Description| Mandatory |
|---|---|---|-----------|
|-|-|-| -         |

#### Response
```json
[
  {
    "category": {
      "id": 1,
      "name": "상의",
      "code": "A"
    },
    "categoryItem": [
      {
        "id": 1,
        "name": "후드 티셔츠",
        "code": "01",
        "parentCode": "A"
      },
      {
        "id": 2,
        "name": "맨투맨",
        "code": "02",
        "parentCode": "A"
      }
    ]
  }, ...
]
```

#### Result Code
|Code|Message|Description|
|---|---|---|
|200|-|카테고리 전체 조회 성공|

***

## Products
| API                                                         | Descriptions            |
|-------------------------------------------------------------|----------------|
| **GET** /products/{productId}                               |제품 단일 조회|
| **GET** /products?page={}&size={}&sort={}                   |제품 전체 조회|
| **GET** /products?page={}&size={}&sort={}&search={}&code={} |제품 리스트 필터 조회|
| **POST** /products                                          |제품 등록|
| **POST** /products                                          |제품 수정|
| **POST** /products/{productId}/delete                       |제품 삭제|

### 제품 단일 조회 GET /products{productId}
- 제품의 id를 이용해 제품 하나의 상세 정보를 조회합니다.

#### Request Header
| Header | Description | Mandatory |
|--------|-------------|-----------|
| -      | -           | -         |

#### Request Parameters
|Parameter|Type|Description| Mandatory |
|---|---|---|-----------|
|productId|Long|제품번호| Y         |

#### Response
```json
{
    "productId": 1,
    "imgFiles": [
        "http://113.30.39.238:7070/images/products/D01W/구두1.jpeg932D/view/0706fa32-727b-44ce-a48f-ef217a2a4d6b.jpeg"
    ],
    "name": "구두1.jpeg932D",
    "price": 40000,
    "code": "D01W",
    "size": "s,m,l,xl,xxl",
    "detailInfo": "http://113.30.39.238:7070/images/products/D01W/구두1.jpeg932D/f3d0fc51-c6ca-425d-b04b-7b74b3f3f73a.jpeg"
}
```

#### Result Code
|Code|Message|Description|
|---|---|---|
|200|-|제품 정보 조회 성공|
|404|존재하지 않거나 삭제된 제품입니다.|제품 조회 실패|

### 제품 전체 조회 GET /products?page={}&size={}&sort={}
- 페이지 번호, 페이지에 표시할 개수, 정렬 기준을 이용해 size만큼의 제품 정보와 유효한 페이지 정보를 조회합니다.

#### Request Header
| Header | Description | Mandatory |
|--------|-------------|-----------|
| -      | -           | -         |

#### Request Parameters
|Parameter|Type| Description    | Mandatory |
|---|---|----------------|-----------|
|page|Integer| 요청 페이지 번호      | N         |
|size|Integer| 페이지 내 표시 제품 개수 | N         |
|sort|Sort| 정렬 조건          | N         |

#### Response
```json
{
    "content": [
        {
            "productId": 1,
            "imgFiles": [
                "http://113.30.39.238:7070/images/products/D01W/구두1.jpeg932D/view/0706fa32-727b-44ce-a48f-ef217a2a4d6b.jpeg"
            ],
            "name": "구두1.jpeg932D",
            "price": 40000,
            "code": "D01W",
            "size": "s,m,l,xl,xxl",
            "detailInfo": "http://113.30.39.238:7070/images/products/D01W/구두1.jpeg932D/f3d0fc51-c6ca-425d-b04b-7b74b3f3f73a.jpeg"
        },
        {
            "productId": 2,
            "imgFiles": [
                "http://113.30.39.238:7070/images/products/D01M/구두2.jpeg166D/view/2f4c8a7a-b3f6-4276-9721-b7c99e3286a0.jpeg"
            ],
            "name": "구두2.jpeg166D",
            "price": 40000,
            "code": "D01M",
            "size": "s,m,l,xl,xxl",
            "detailInfo": "http://113.30.39.238:7070/images/products/D01M/구두2.jpeg166D/cb60254c-f1e2-4aba-b24a-4c6ee052c2d5.jpeg"
        },
        {
            "productId": 3,
            "imgFiles": [
                "http://113.30.39.238:7070/images/products/D01W/구두3.jpeg357D/view/e9dbf97f-9011-4116-afdc-0d962d3ed1a5.jpeg"
            ],
            "name": "구두3.jpeg357D",
            "price": 50000,
            "code": "D01W",
            "size": "s,m,l,xl,xxl",
            "detailInfo": "http://113.30.39.238:7070/images/products/D01W/구두3.jpeg357D/38f13916-26e8-4ee9-a992-4a9c44612832.jpeg"
        }
    ],
    "pageable": {
        "sort": {
            "unsorted": true,
            "sorted": false,
            "empty": true
        },
        "pageNumber": 0,
        "pageSize": 3,
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "totalPages": 27,
    "totalElements": 80,
    "last": false,
    "numberOfElements": 3,
    "size": 3,
    "first": true,
    "sort": {
        "unsorted": true,
        "sorted": false,
        "empty": true
    },
    "number": 0,
    "empty": false
}
```

#### Result Code
|Code|Message|Description|
|---|---|---|
|200|-|제품 전체 조회 성공|
|404|존재하지 않거나 삭제된 제품입니다.|제품 전체 조회 실패|

### 제품 필터 조회 GET /products?page={}&size={}&sort={}&search={}&code={}
- 제품 전체 조회에 검색어와 카테고리 정보가 추가된 형태입니다. 제품 정보 조회시 검색어와 카테고리 정보를 반영합니다.

#### Request Header
| Header | Description | Mandatory |
|--------|-------------|-----------|
| -      | -           | -         |

#### Request Parameters
|Parameter|Type| Description    | Mandatory |
|---|---|----------------|-----------|
|page|Integer| 요청 페이지 번호      | N         |
|size|Integer| 페이지 내 표시 제품 개수 | N         |
|sort|Sort| 정렬 조건          | N         |
|search|String| 검색어            | N         |
|code|String| 제품 분류 번호       | N         |

#### Response
- search=구
```json
{
    "content": [
        {
            "productId": 1,
            "imgFiles": [
                "http://113.30.39.238:7070/images/products/D01W/구두1.jpeg932D/view/0706fa32-727b-44ce-a48f-ef217a2a4d6b.jpeg"
            ],
            "name": "구두1.jpeg932D",
            "price": 40000,
            "code": "D01W",
            "size": "s,m,l,xl,xxl",
            "detailInfo": "http://113.30.39.238:7070/images/products/D01W/구두1.jpeg932D/f3d0fc51-c6ca-425d-b04b-7b74b3f3f73a.jpeg"
        },
        {
            "productId": 2,
            "imgFiles": [
                "http://113.30.39.238:7070/images/products/D01M/구두2.jpeg166D/view/2f4c8a7a-b3f6-4276-9721-b7c99e3286a0.jpeg"
            ],
            "name": "구두2.jpeg166D",
            "price": 40000,
            "code": "D01M",
            "size": "s,m,l,xl,xxl",
            "detailInfo": "http://113.30.39.238:7070/images/products/D01M/구두2.jpeg166D/cb60254c-f1e2-4aba-b24a-4c6ee052c2d5.jpeg"
        },
        {
            "productId": 3,
            "imgFiles": [
                "http://113.30.39.238:7070/images/products/D01W/구두3.jpeg357D/view/e9dbf97f-9011-4116-afdc-0d962d3ed1a5.jpeg"
            ],
            "name": "구두3.jpeg357D",
            "price": 50000,
            "code": "D01W",
            "size": "s,m,l,xl,xxl",
            "detailInfo": "http://113.30.39.238:7070/images/products/D01W/구두3.jpeg357D/38f13916-26e8-4ee9-a992-4a9c44612832.jpeg"
        }
    ],
    "pageable": {
        "sort": {
            "unsorted": true,
            "sorted": false,
            "empty": true
        },
        "pageNumber": 0,
        "pageSize": 3,
        "offset": 0,
        "paged": true,
        "unpaged": false
    },
    "totalPages": 27,
    "totalElements": 80,
    "last": false,
    "numberOfElements": 3,
    "size": 3,
    "first": true,
    "sort": {
        "unsorted": true,
        "sorted": false,
        "empty": true
    },
    "number": 0,
    "empty": false
}
```

#### Result Code
|Code|Message|Description|
|---|---|---|
|200|-|제품 필터 조회 성공|
|404|존재하지 않거나 삭제된 제품입니다.|제품 필터 조회 실패|

### 제품 등록 POST /products
- 제품 정보를 등록합니다.

#### Request Header
| Header | Description | Mandatory |
|--------|-------------|-----------|
| -      | -           | -         |

#### Request Parameters
|Parameter|Type| Description    | Mandatory |
|---|---|----------------|-----------|
|imgFiles|MultipartFile| 제품 이미지 파일      | Y         |
|name|String| 제품명            | Y         |
|price|Integer| 제품 가격, 0원 이상   | Y         |
|code|String| 제품 분류 번호       | Y         |
|detailInfo|String| 제품 상세설명 이미지 파일 | Y         |
|size|String| 사이즈 정보         | Y         |

#### Response
```json
81
```

#### Result Code
|Code|Message|Description|
|---|---|---|
|200|-|제품 등록 성공|
|400|제품 분류번호가 필요합니다.|제품 등록 정보 오류|
|400|중복된 제품 이름입니다.|제품 등록 정보 오류|
|400|가격은 0원 이상이어야 합니다.|제품 등록 정보 오류|
|400|제품 이름이 필요합니다.|제품 등록 정보 오류|
|400|등록할 이미지가 필요합니다.|제품 등록 정보 오류|
|400|제품 분류번호가 필요합니다.|제품 등록 정보 오류|


### 제품 수정 POST /products/update
- 제품 정보를 수정합니다.

#### Request Header
| Header | Description | Mandatory |
|--------|-------------|-----------|
| -      | -           | -         |

#### Request Parameters
|Parameter|Type| Description    | Mandatory |
|---|---|----------------|-----------|
|productId|Long| 제품 번호, hidden  | Y         |
|imgFiles|MultipartFile| 제품 이미지 파일      | Y         |
|name|String| 제품명            | Y         |
|price|Integer| 제품 가격, 0원 이상   | Y         |
|code|String| 제품 분류 번호       | Y         |
|detailInfo|String| 제품 상세설명 이미지 파일 | Y         |
|size|String| 사이즈 정보         | Y         |

#### Response
```json
```

#### Result Code
|Code|Message|Description|
|---|---|---|
|200|-|제품 수정 성공|
|400|제품 분류번호가 필요합니다.|제품 수정 정보 오류|
|400|중복된 제품 이름입니다.|제품 수정 정보 오류|
|400|가격은 0원 이상이어야 합니다.|제품 수정 정보 오류|
|400|제품 이름이 필요합니다.|제품 수정 정보 오류|
|400|등록할 이미지가 필요합니다.|제품 수정 정보 오류|
|400|제품 분류번호가 필요합니다.|제품 수정 정보 오류|

-------

## Members
| API                                    |Description|
|----------------------------------------|---|
| **POST** /members/create               |회원가입|
| **POST** /members/login                |로그인|
| **POST** /members/logout               |로그아웃|
| **POST** /members/certificate/email    |이메일 인증|
| **POST** /members/certificate/nickname |아이디 찾기|
| **POST** /members/certificate/password |비밀번호 찾기|
| **POST** /members/refresh              |토큰 재발행|

### **회원 가입 POST /members/create**

- 클라이언트에서 회원의 아이디, 비밀번호, 이메일, 생년월일, 전화번호를 보내줍니다.

#### Request Header
| Header | Description | Mandatory |
|--------|-------------|-----------|
| -      | -           | -         |

#### Request Parameters
|Parameters|Type| Description |Mandatory|
|---|---|---------|---|
|nickName|String| 회원 아이디  |Y|
|password|String| 회원 비밀번호 |Y|
|email|String| 회원 이메일, email 형식 |Y|
|birthday|String| 회원 생년월일 |N|
|phoneNumber|String| 회원 전화번호, 010-XXXX-XXXX 형식 |N|

#### Response
```JSON
```

#### Result Code
|Code|Message|Description|
|---|---|--|
|200|-|회원가입 성공|
|400|아이디를 입력해야합니다.|회원 등록 정보 오류|
|400|이메일을 입력해야합니다.|회원 등록 정보 오류|
|400|이메일 형식이 잘못되었습니다.|회원 등록 정보 오류|
|400|패스워드를 입력해야합니다.|회원 등록 정보 오류|
|400|핸드폰 번호 형식이 잘못되었습니다.|회원 등록 정보 오류|
|400|중복된 회원 아이디입니다.|회원 등록 정보 오류|

### **로그인 POST /members/login**

- 클라이언트에서 회원의 아이디, 비밀번호를 보내주고, 서버에서 토큰을 클라이언트로 보냅니다.

#### Request Header
| Header | Description | Mandatory |
|--------|-------------|-----------|
| -      | -           | -         |

#### Request Parameters
|Parameters|Type| Description |Mandatory|
|---|---|-----------|---|
|nickName|String| 회원 아이디    |Y|
|password|String| 회원 비밀번호 |Y|

#### Response
```JSON
{
    "nickName": "test",
    "loginToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJzbWFydCIsImlhdCI6MTY3NjE5NjM2MiwiZXhwIjoxNjc2MTk4MTYyLCJtZW1iZXJJZCI6IjEiLCJuaWNrTmFtZSI6MSwiZW1haWwiOiJ0ZXN0QHRlc3QuY29tIiwicGhvbmVOdW1iZXIiOiIiLCJiaXJ0aGRheSI6IiJ9.ScU4WoN6bexSrVnlNthfpgmE7MsnzmZZljyOhFoYe7g",
    "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJzbWFydCIsImlhdCI6MTY3NjE5NjM2MiwiZXhwIjoxNjc2MjAzNTYyLCJtZW1iZXJJZCI6IjEifQ.jEkrUcvXTOhg0eOF0GQ7S4pvQwCUtnaziU2fZi3kvGI"
}
```

#### Result Code
|Code|Message| Description  |
|---|---|--------------|
|200|-| 로그인 성공       |
|404|존재하지 않는 회원입니다.| 로그인 입력 정보 오류 |

### **로그아웃 POST /members/logout**

- 클라이언트에서 회원의 로그인 토큰을 인증 헤더에 보내줍니다.

#### Request Header
|Header| Description                |Mandatory|
|---|----------------------------|---|
|Authorization| TokenType + 회원의 loginToken |Y|

#### Request Parameters
|Parameter|Type|Description| Mandatory |
|---|---|---|-----------|
|-|-|-| -         |

#### Response
```JSON
```

#### Result Code
| Code |Message| Description |
|------|---|-------------|
| 200  |-| 로그아웃 성공     |
| 401  |JWT가 만료되었습니다.| JWT 인증 오류 |
| 401  | JWT의 내용이 잘못되었습니다. | JWT 인증 오류 |
| 401  | JWT가 존재하지 않습니다. | JWT 인증 오류 |

### **이메일 인증 POST /members/certificate/email**

- 클라이언트에서 회원의 이메일을 보내줍니다.

#### Request Parameters
|Parameters|Type| Description |Mandatory|
|---|---|------------|---|
|email|String| 회원 이메일     |Y|

#### Response
```JSON
```

#### Result Code
| Code | Message   | Description |
|------|-----------|-------------|
| 200  | -         | 이메일 인증 성공    |
| 400  |이미 가입된 이메일입니다.| 이메일 인증 오류 |

### **아이디 찾기 POST /members/certificate/nickName**

- 클라이언트에서 회원의 이메일을 보내줍니다.

#### Request Parameters
|Parameters|Type| Description |Mandatory|
|---|---|------------|---|
|email|String| 회원 이메일     |Y|

#### Response
```JSON
```

#### Result Code
| Code | Message   | Description  |
|------|-----------|--------------|
| 200  | -         | 아이디 찾기 성공    |
| 404  |유효하지 않은 이메일입니다.| 이메일 입력 정보 오류 |

### **비밀번호 찾기 POST /members/certificate/password**

- 클라이언트에서 회원의 이메일과 아이디를 보내줍니다.

#### Request Parameters
|Parameters|Type| Description |Mandatory|
|---|---|-----------|---|
|email|String| 회원 이메일    |Y|
|nickName|String| 회원 아이디  |Y|

#### Response
```JSON
```

#### Result Code
| Code | Message   | Description |
|------|-----------|-------------|
| 200  | -         | 비밀번호 찾기 성공  |
| 404  |존재하지 않는 회원입니다.| 회원 입력 정보 오류 |

### **토큰 재발행 POST /members/refresh**

- 클라이언트에서 회원의 리프레시 토큰을 인증 헤더에 보내줍니다.

#### Request Header
|Header| Description                  |Mandatory|
|---|------------------------------|---|
|Authorization| TokenType + 회원의 refreshToken |Y|

#### Request Parameters
|Parameter|Type|Description| Mandatory |
|---|---|---|-----------|
|-|-|-| -         |

#### Response
``` JSON
{
    "nickName": "test",
    "loginToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJzbWFydCIsImlhdCI6MTY3NjE5ODEwNiwiZXhwIjoxNjc2MTk5OTA2LCJtZW1iZXJJZCI6IjIiLCJuaWNrTmFtZSI6MiwiZW1haWwiOiJraGo0MDI4NkBuYXZlci5jb20iLCJwaG9uZU51bWJlciI6IiIsImJpcnRoZGF5IjoiIn0.4tFEcJh9tjxvXwXT-r23HVsqbf_aFI_b3pwd8eyFAdk",
    "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJzbWFydCIsImlhdCI6MTY3NjE5ODEwNiwiZXhwIjoxNjc2MjA1MzA2LCJtZW1iZXJJZCI6IjIifQ.vg4e0ZvvfroIIHctcizH6hTU2lnnRpa3BHwmfNDD7MU"
}
```

#### Result Code
| Code | Message   | Description  |
|------|-----------|--------------|
| 200  | -         | JWT 재발행 성공   |
| 401  |JWT가 만료되었습니다.| JWT 인증 오류    |
| 401  | JWT의 내용이 잘못되었습니다. | JWT 인증 오류    |
| 401  | JWT가 존재하지 않습니다. | JWT 인증 오류    |
|404|존재하지 않는 회원입니다.| JWT 저장 정보 오류 |

## Orders
|API          | Description |
|--------------|-------------|
|**GET** /orders| 주문 목록 조회    |
|**POST** /orders| 주문 등록       |
|**POST** /orders/cancel| 주문 취소       |
|**POST** /orders/refund| 주문 환불       |

### **주문 목록 조회 GET /orders**
- 클라이언트에서 회원의 로그인 토큰을 인증 헤더로 보내주면, 회원의 주문 목록을 조회합니다.

#### Request Header
|Header| Description                |Mandatory|
|--------|----------------------------|--------|
|Authorization| TokenType + 회원의 loginToken |Y|

#### Request Parameters
|Parameter|Type|Description| Mandatory |
|---|---|---|-----------|
|-|-|-| -         |

#### Response
```JSON
[
    {
        "orderId": 1,
        "orderItemInfoDtoList": [
            {
                "productId": 80,
                "orderItemId": 1,
                "thumbnail": "http://113.30.39.238:7070/images/products/A01M/회색 후드 티셔츠10.jpeg23A/view/cb42d1a9-bf36-483a-8a15-0794afbc342c.jpeg",
                "name": "회색 후드 티셔츠10.jpeg23A",
                "size": "s",
                "quantity": 1,
                "price": 30000,
                "deliveryStatus": "대기중"
            }
        ]
    }
]
```

#### Result Code
| Code | Message   | Description  |
|------|-----------|--------------|
| 200  | -         | 주문 목록 조회 성공  |
| 401  |JWT가 만료되었습니다.| JWT 인증 오류    |
| 401  | JWT의 내용이 잘못되었습니다. | JWT 인증 오류    |
| 401  | JWT가 존재하지 않습니다. | JWT 인증 오류    |
| 404  |존재하지 않는 회원입니다.| JWT 저장 정보 오류 |

### **주문 등록 POST /orders**
- 클라이언트에서 장바구니 제품을 바디에, 회원의 로그인 토큰을 인증 헤더로 보내줍니다.

#### Request Header
|Header| Description                |Mandatory|
|--------|----------------------------|--------|
|Authorization| TokenType + 회원의 loginToken |Y|

#### Request Parameters
| Parameter        | Type    | Description                       | Mandatory |
|------------------|---------|-----------------------------------|-----------|
| OrderSaveDto     | Object  | 주문 정보, orderItemSaveDto를 List로 포함 | Y         |
| OrderItemSaveDto | Object  | 주문 제품 정보, 하위 정보 포함                | Y         |
| productId        | Long    | 제품 번호                             | Y         |
| size             | String  | 제품 사이즈                            | Y         |
| quantity         | Integer | 제품 수량                             | Y         |

#### Response
```JSON
```

#### Result Code
| Code | Message   | Description  |
|------|-----------|--------------|
| 200  | -         | 주문 목록 조회 성공  |
| 401  |JWT가 만료되었습니다.| JWT 인증 오류    |
| 401  | JWT의 내용이 잘못되었습니다. | JWT 인증 오류    |
| 401  | JWT가 존재하지 않습니다. | JWT 인증 오류    |

### **주문 취소 POST /orders/cancel**
- 클라이언트에서 주문 제품 번호와 사유를 보내줍니다.

#### Request Header
|Header| Description                |Mandatory|
|--------|----------------------------|--------|
|Authorization| TokenType + 회원의 loginToken |Y|

#### Request Parameters
|Parameter|Type|Description| Mandatory |
|---|---|---|-----------|
|orderItemId|Integer|주문 제품 번호|Y         |
|reason|String|취소 사유|Y         |

#### Response
```JSON
```

#### Result Code
| Code | Message   | Description |
|------|-----------|-------------|
| 200  | -         | 주문 취소 성공    |
| 401  |JWT가 만료되었습니다.| JWT 인증 오류   |
| 401  | JWT의 내용이 잘못되었습니다. | JWT 인증 오류   |
| 401  | JWT가 존재하지 않습니다. | JWT 인증 오류   |
| 404  |존재하지 않는 주문 아이템입니다.| 주문 제품 입력 정보 오류 |

### **주문 환불 POST /orders/refund**
- 클라이언트에서 클라이언트에서 주문 제품 번호와 사유를 보내줍니다.

#### Request Header
|Header| Description                |Mandatory|
|--------|----------------------------|--------|
|Authorization| TokenType + 회원의 loginToken |Y|

#### Request Parameters
|Parameter|Type|Description| Mandatory |
|---|---|---|-----------|
|orderItemId|Integer|주문 아이템 번호|Y         |
|reason|String|환불 사유|Y         |

#### Response
```JSON
```

#### Result Code
| Code | Message   | Description    |
|------|-----------|----------------|
| 200  | -         | 주문 환불 성공       |
| 401  |JWT가 만료되었습니다.| JWT 인증 오류      |
| 401  | JWT의 내용이 잘못되었습니다. | JWT 인증 오류      |
| 401  | JWT가 존재하지 않습니다. | JWT 인증 오류      |
| 404  |존재하지 않는 주문 아이템입니다.| 주문 제품 입력 정보 오류 |