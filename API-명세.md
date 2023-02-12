## Category

|API| Descriptions            |비고|
|---|----------------|---|
| GET : /category |카테고리 전체 조회||

### 카테고리 전체 조회 GET : /category
- 유효한 전체 카테고리 정보를 조회합니다.

#### Request Parameters
|Parameter|Type|Description|
|---|---|---|
|-|-|-|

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
|200|-|전체 카테고리 정보 조회 성공|

***

## Products
|API| Descriptions            |비고|
|---|----------------|---|
|GET : /products/{productId}|제품 단일 조회||
|GET : /products?page={}&size={}&sort={}|제품 전체 조회||
|GET : /products?page={}&size={}&sort={}&search={}&code={}|제품 리스트 필터 조회||
|POST : /products|제품 등록||
|POST : /products|제품 수정||
|POST : /products/{productId}/delete|제품 삭제||

### 제품 단일 조회 GET : /products{productId}
- 제품의 id를 이용해 제품 하나의 상세 정보를 조회합니다.

#### Request Parameters
|Parameter|Type|Description|
|---|---|---|
|productId|Long|제품번호|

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

### 제품 전체 조회 GET : /products?page={}&size={}&sort={}
- 페이지 번호, 페이지에 표시할 개수, 정렬 기준을 이용해 size만큼의 제품 정보와 유효한 페이지 정보를 조회합니다.

#### Request Parameters
|Parameter|Type|Description|
|---|---|---|
|page|Integer|요청 페이지 index, default=0|
|size|Integer|페이지 내 표시 제품 개수, default=20|
|sort|Sort|정렬 조건|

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

### 제품 필터 조회 GET : /products?page={}&size={}&sort={}&search={}&code={}
- 제품 전체 조회에 검색어와 카테고리 정보가 추가된 형태입니다. 제품 정보 조회시 검색어와 카테고리 정보를 반영합니다.

#### Request Parameters
|Parameter|Type|Description|
|---|---|---|
|page|Integer|요청 페이지 index, default=0|
|size|Integer|페이지 내 표시 제품 개수, default=0|
|sort|Sort|정렬 조건|
|search|String|검색어, default=""|
|code|String|제품 분류 번호, default=""|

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

### 제품 등록 POST : /products
- 제품 정보를 등록합니다.

#### Request Parameters
|Parameter|Type|Description|
|---|---|---|
|imgFiles|MultipartFile|제품 이미지 파일, 최소 1개 이상|
|name|String|제품명|
|price|Integer|제품 가격|
|code|String|제품 분류 번호|
|detailInfo|String|제품 상세설명 이미지 파일, 최소 1개 이상|
|size|String|사이즈 정보|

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
|400|제품 분류번호가 필요합니다.|제품 수정 정보 오류|


### 제품 수정 POST : /products/update
- 제품 정보를 수정합니다.

#### Request Parameters
|Parameter|Type|Description|
|---|---|---|
|productId|Long|제품 번호, hidden|
|imgFiles|MultipartFile|제품 이미지 파일, 최소 1개 이상|
|name|String|제품명|
|price|Integer|제품 가격|
|code|String|제품 분류 번호|
|detailInfo|String|제품 상세설명 이미지 파일, 최소 1개 이상|
|size|String|사이즈 정보|

#### Response
```json
81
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

### 제품 삭제 POST : /products/{productId}/delete
- 제품을 삭제합니다.

#### Request Parameters
|Parameter|Type|Description|
|---|---|---|
|productId|Long|제품 번호|

#### Response
```json

```

#### Result Code
|Code|Message|Description|
|---|---|---|
|200|-|제품 삭제 성공|

## Members
|URL|Description|
|---|---|
|**POST** /members/create|회원가입|
|**POST** /members/login|로그인|
|**POST** /members/logout|로그아웃|
|**POST** /members/certificate/email|이메일 인증|
|**POST** /members/certificate/nickName|아이디 찾기|
|**POST** /members/certificate/password|비밀번호 찾기|
|**POST** /members/refresh|토큰 재발행|

- **회원 가입 POST /members/create**

클라이언트에서 사용자의 아이디, 비밀번호, 이메일, 생년월일, 전화번호를 보내줍니다.

Request Body
|Body|Type|Description|Mandatory|
|---|---|---|---|
|nickName|string|사용자의 아이디|Y|
|password|string|사용자의 비밀번호|Y|
|email|string|사용자의 이메일|Y|
|birthday|string|사용자의 생년월일|N|
|phoneNumber|string|사용자의 전화번호|N|

Response Body

회원가입 성공
```JSON
status 201
```

- **로그인 POST /members/login**

클라이언트에서 사용자의 아이디, 비밀번호를 보내주고, 서버에서 토큰을 클라이언트로 보냅니다.

Request Body
|Body|Type|Description|Mandatory|
|---|---|---|---|
|nickName|string|사용자의 아이디|Y|
|password|string|사용자의 비밀번호|Y|

Response Body
```JSON
{
    "nickName": "test",
    "loginToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJzbWFydCIsImlhdCI6MTY3NjE5NjM2MiwiZXhwIjoxNjc2MTk4MTYyLCJtZW1iZXJJZCI6IjEiLCJuaWNrTmFtZSI6MSwiZW1haWwiOiJ0ZXN0QHRlc3QuY29tIiwicGhvbmVOdW1iZXIiOiIiLCJiaXJ0aGRheSI6IiJ9.ScU4WoN6bexSrVnlNthfpgmE7MsnzmZZljyOhFoYe7g",
    "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJzbWFydCIsImlhdCI6MTY3NjE5NjM2MiwiZXhwIjoxNjc2MjAzNTYyLCJtZW1iZXJJZCI6IjEifQ.jEkrUcvXTOhg0eOF0GQ7S4pvQwCUtnaziU2fZi3kvGI"
}
```

- **로그아웃 POST /members/logout**

클라이언트에서 사용자의 로그인 토큰을 인증 헤더에 보내줍니다.

Request Header
|Header|Description|Mandatory|
|---|---|---|
|Authorization|사용자의 loginToken|Y|

Response Body

로그아웃 성공
```JSON
status 200
```

- **이메일 인증 POST /members/certificate/email**

클라이언트에서 사용자의 이메일을 보내줍니다.

Request Body
|Body|Type|Description|Mandatory|
|---|---|---|---|
|email|string|사용자의 이메일|Y|

Response Body

이메일 인증 성공
```JSON
status 200
```

- **아이디 찾기 POST /members/certificate/nickName**

클라이언트에서 사용자의 이메일을 보내줍니다.

Request Body
|Body|Type|Description|Mandatory|
|---|---|---|---|
|email|string|사용자의 이메일|Y|

Response Body

이메일 인증 성공
```JSON
status 200
```

- **비밀번호 찾기 POST /members/certificate/password**

클라이언트에서 사용자의 이메일과 아이디를 보내줍니다.

Request Body
|Body|Type|Description|Mandatory|
|---|---|---|---|
|email|string|사용자의 이메일|Y|
|nickName|string|사용자의 아이디|Y|

Response Body

이메일, 아이디 인증 성공
```JSON
status 200
```

- **토큰 재발행 POST /members/refresh**

클라이언트에서 사용자의 리프레시 토큰을 인증 헤더에 보내줍니다.

Request Header
|Header|Description|Mandatory|
|---|---|---|
|Authorization|사용자의 refreshToken|Y|

Response Body

``` JSON
{
    "nickName": "test",
    "loginToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJzbWFydCIsImlhdCI6MTY3NjE5ODEwNiwiZXhwIjoxNjc2MTk5OTA2LCJtZW1iZXJJZCI6IjIiLCJuaWNrTmFtZSI6MiwiZW1haWwiOiJraGo0MDI4NkBuYXZlci5jb20iLCJwaG9uZU51bWJlciI6IiIsImJpcnRoZGF5IjoiIn0.4tFEcJh9tjxvXwXT-r23HVsqbf_aFI_b3pwd8eyFAdk",
    "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJzbWFydCIsImlhdCI6MTY3NjE5ODEwNiwiZXhwIjoxNjc2MjA1MzA2LCJtZW1iZXJJZCI6IjIifQ.vg4e0ZvvfroIIHctcizH6hTU2lnnRpa3BHwmfNDD7MU"
}
```



------------------

***

## 회원 단일 조회
Get : members (Cookie로 회원 정보 조회)

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|memberId|String|Y|memberid||아이디|
|email|String|Y|test@test.com||이메일|
|birthday|LocalDate|N|2022.01.01||생일|
|phone|String|N|01000000000||번호|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 회원 가입
Post : members

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|memberId|String|Y|hong11||아이디|
|password|String|Y|hongpw12||비밀번호|
|email|String|Y|hong11@naver.com||이메일 인증|
|birthday|LocalDate|N|2022.01.01||생일|
|phone|String|N|01000000000||번호|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 회원 수정
Post : members/update (Cookie로 회원 정보 조회)

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|memberId|String|Y|hong11||아이디|
|password|String|Y|hongpw12||비밀번호|
|email|String|Y|hong11@naver.com||이메일 인증|
|birthday|LocalDate|N|2022.01.01||생일|
|phone|String|N|01000000000||번호|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 회원 삭제
Post : members/delete (Cookie로 회원 정보 조회)

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 회원 주문 조회
Get : orders (Cookie로 회원 정보 조회)

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|orderId|Long|Y|1||주문 번호|
|productId|Long|Y|2||제품 번호|
|thumbnail|String|Y|/products/code/productName/view/img1.png||제품 썸네일|
|name|String|Y|nike_edition||제품명|
|totalPrice|Integer|Y|1000000||총 금액|
|size|String|Y|s||주문한 사이즈|
|quantity|Integer|Y|10||수량|
|deliveryStatus|String|Y|준비중,배송중,도착완료||전달 상태|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 주문 등록
Post : orders (Cookie로 회원 정보 조회)

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|productId|Integer|Y|1||제품 번호|
|quantity|Integer|Y|10||수량|
|size|String|Y|s||사이즈|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 주문 취소
Get : orders/cancel (Cookie로 회원 정보 조회)

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|orderId|Integer|Y|1||주문번호|
|reason|String|Y|단순 변심||취소사유|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 주문 반품(환불)
Get : orders/refund (Cookie로 회원 정보 조회)

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|orderId|Integer|Y|1||주문번호|
|reason|String|Y|단순 변심||취소사유|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|