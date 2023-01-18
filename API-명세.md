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
|createDate|LocalDateTime|Y|||제품 등록 날짜|
|Size||Y|||사이즈 정보|
|s|Integer|N|15|||
|m|Integer|N|20|||
|l|Integer|N|25|||
|xl|Integer|N|30|||
|xxl|Integer|N|35|||

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

## 제품 전체 조회
Get : products

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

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
|createDate|LocalDateTime|Y|||제품 등록 날짜|
|Size||Y|||사이즈 정보|
|s|Integer|N|15|||
|m|Integer|N|20|||
|l|Integer|N|25|||
|xl|Integer|N|30|||
|xxl|Integer|N|35|||

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

## 제품 리스트 필터 조회
Get : products/filter?code={}&option={}

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|code|String|Yes|products/filter?code=A01W&option=0101||제품 분류번호 (bitMap 이용)|
|option|Long|Yes|products/filter?code=A01W&option=0101|0|제품 정렬 기준 1 - 등록일 기준 (0:최신순, 1:오래된순), 2 - 가격 기준 (0:낮은순,1:높은순)|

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
|createDate|LocalDateTime|Y|||제품 등록 날짜|
|Size||Y|||사이즈 정보|
|s|Integer|N|15|||
|m|Integer|N|20|||
|l|Integer|N|25|||
|xl|Integer|N|30|||
|xxl|Integer|N|35|||

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

## 제품 등록 양식
Get : products/create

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

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

## 제품 수정 양식
Get : products/{productId}/update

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

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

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
|Size||Y|||사이즈 정보|
|s|Integer|N|15|||
|m|Integer|N|20|||
|l|Integer|N|25|||
|xl|Integer|N|30|||
|xxl|Integer|N|35|||

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Y|1||등록한 제품 번호|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

## 제품 수정
Post : products/{productId}/update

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
|Size||Y|||사이즈 정보|
|s|Integer|N|15|||
|m|Integer|N|20|||
|l|Integer|N|25|||
|xl|Integer|N|30|||
|xxl|Integer|N|35|||

#### Response Body
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Y|1||수정한 제품 번호|

#### Response Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|

## 제품 삭제
Delete : products/{productId}

#### Request Param
|Name|Type|Mandatory|Example|Default|Description|
|---|---|---|---|---|---|
|id|Long|Yes|products/1||제품번호|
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