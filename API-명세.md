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

Request Body
|Body|Type|Description|Mandatory|
|---|---|---|---|
|nickName|string|사용자의 아이디|Y|
|password|string|사용자의 비밀번호|Y|
|email|string|사용자의 이메일|Y|
|birthday|string|사용자의 생년월일|N|
|phoneNumber|string|사용자의 아이디|N|



------------------

## products
|URL|Description|
|---|---|
|Get /products/filter?page=0&size=20&sort='id,DESC'&search='후드'&code='A'|제품 조회|
|POST /products|제품 등록|
|POST /products/update|제품 수정|
|POST /products/delete|제품 삭제|






## 카테고리
Get : category

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|Category|||||카테고리|
|id|Long|Y|1||번호|
|name|String|Y|상의||이름|
|code|String|Y|A||코드|
|||||||
|CategoryItem|||||상세카테고리|
|id|Long|Y|1||번호|
|name|String|Y|맨투맨||이름|
|code|String|Y|02||코드|
|parentCode|String|Y|A||상위 코드|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 제품 단일 조회
Get : products/{productId}

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Yes|products/1||제품번호|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Y|1||제품번호|
|imgFiles|String[]|Y|/products/code/productName/view/img1.png||제품 이미지 경로|
|name|String|Y|nike_edition||제품명|
|price|Integer|Y|1000000||제품 가격|
|code|String|Y|A01W||제품 분류번호|
|detailInfo|String|Y|/products/code/productName/detailInfo.png||제품 상세정보 이미지 경로|
|size||Y|s,m,l||사이즈 정보|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 제품 전체 조회
Get: products?page={}&size={}&sort={}

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|page|Integer|N|page=0|0|요청 페이지 index|
|size|Integer|N|size=5|0|페이지 내 제품 개수|
|sort|Sort|N|sort='id,desc'|'id,asc'|정렬 조건|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Y|1||제품번호|
|imgFiles|String[]|Y|/products/code/productName/view/img1.png||제품 이미지 경로|
|name|String|Y|nike_edition||제품명|
|price|Integer|Y|1000000||제품 가격|
|code|String|Y|A01W||제품 분류번호|
|detailInfo|String|Y|/products/code/productName/detailInfo.png||제품 상세정보 이미지 경로|
|size||Y|s,m,l||사이즈 정보|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 제품 리스트 필터 조회
Get: products?page={}&size={}&page={}&sort={}&search={}&code={}

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|page|Integer|N|page=0|0|요청 페이지 index|
|size|Integer|N|size=5|0|페이지 내 제품 개수|
|sort|Sort|N|sort='id,desc'|'id,asc'|정렬 조건|
|code|Integer|N|code=A01M|""|카테고리 검색|
|search|Integer|N|search=맨투맨|""|제품명 검색|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Y|1||제품번호|
|imgFiles|String[]|Y|/products/code/productName/view/img1.png||제품 이미지 경로|
|name|String|Y|nike_edition||제품명|
|price|Integer|Y|1000000||제품 가격|
|code|String|Y|A01W||제품 분류번호|
|detailInfo|String|Y|/products/code/productName/detailInfo.png||제품 상세정보 이미지 경로|
|size||Y|s,m,l||사이즈 정보|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 제품 등록
Post : products

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|imgFiles|imgFiles|Y|img1.png||제품 이미지 파일|
|name|String|Y|product1||제품명|
|price|Integer|Y|1000||제품 가격|
|code|String|Y|A01M||제품 분류번호|
|detailInfo|String|Y|detailInfo.png||제품 상세설명 이미지 파일|
|size||Y|s,m,l||사이즈 정보|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Y|1||등록한 제품 번호|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 제품 수정
Post : products/update

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Yes|products/1||제품번호|

#### Request Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Y|1||제품 번호, hidden|
|imgFiles|imgFiles|Y|img1.png||제품 이미지 파일|
|name|String|Y|product1||제품명|
|price|Integer|Y|1000||제품 가격|
|code|String|Y|A01M||제품 분류번호|
|detailInfo|String|Y|detailInfo.png||제품 상세설명 이미지 파일|
|size||Y|s,m,l||사이즈 정보|

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Y|1||제품 번호|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

***

## 제품 삭제
Post : products/{productId}/delete

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Y|1||제거할 제품 번호|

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