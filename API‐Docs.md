# API 명세

이 프로젝트의 주요 API 목록입니다.

## 📌 인증 관련 API
### 🔹 카카오 로그인 API

- EndPoint : `GET /api/v1/auth/kakao-login`
- Query Params : `?code=string`

-Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {
    "accessToken": "string",
    "user": {
      "id": 0,
      "email": "string",
      "nickname": "string",
      "alertType": "NONE"
    }
  }
}
```

### 🔹 Token Refersh API

- EndPoint : `POST /api/v1/auth/refresh`
- Query Params : `?refreshToken=string`

- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {
    "accessToken": "string"
  }
}
```

### 🔹 로그인 API

- EndPoint : `POST /api/v1/auth/login`
- Request

```json
{
  "email": "string",
  "password": "stringst"
}
```

- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {
    "accessToken": "string",
    "user": {
      "id": 0,
      "email": "string",
      "nickname": "string",
      "alertType": "NONE"
    }
  }
}
```

## 📌 가격 알림 API
### 🔹 알림 등록 리스트 API

- EndPoint : `GET /api/v1/price-alerts`
- Query Params : `?page=0&size=10&sort=asc`

- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {
    "totalPages": 0,
    "totalElements": 0,
    "size": 0,
    "content": [
      {
        "id": 0,
        "productId": 0,
        "productName": "string",
        "productImageUrl": "string",
        "latestPrice": 0,
        "targetPrice": 0,
        "isActive": true,
        "createdAt": "2025-06-08T14:23:37.230Z"
      }
    ],
    "number": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageable": {
      "offset": 0,
      "sort": {
        "empty": true,
        "sorted": true,
        "unsorted": true
      },
      "paged": true,
      "unpaged": true,
      "pageNumber": 0,
      "pageSize": 0
    },
    "numberOfElements": 0,
    "first": true,
    "last": true,
    "empty": true
  }
}
```

### 🔹 상품 가격 알림 제거 API

- EndPoint : `PATCH /api/v1/price-alerts/{productId}`
- Query Params : `?productId=1`

- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {}
}
```

### 🔹 가격 알림 등록 API

- EndPoint : `POST /api/v1/price-alerts`
- Request

```json
{
  "productId": 0,
  "targetPrice": 1
}
```

- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {}
}
```

## 📌 상품 API
### 🔹 상품 리스트 API

- EndPoint : `GET /api/v1/products`
- Query Params : `?page=0&size=10&sort=DESC`
- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {
    "totalPages": 0,
    "totalElements": 0,
    "size": 0,
    "content": [
      {
        "id": 0,
        "name": "string",
        "purchaseUrl": "string",
        "description": "string",
        "price": 0,
        "createdAt": "2025-06-08T14:29:13.000Z"
      }
    ],
    "number": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageable": {
      "offset": 0,
      "sort": {
        "empty": true,
        "sorted": true,
        "unsorted": true
      },
      "paged": true,
      "unpaged": true,
      "pageNumber": 0,
      "pageSize": 0
    },
    "numberOfElements": 0,
    "first": true,
    "last": true,
    "empty": true
  }
}
```

### 🔹 특정 상품 상세 API

- EndPoint : `GET /api/v1/products/{prodcutId}`
- Query Params : `?productId=1`
- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {
    "id": 0,
    "name": "string",
    "category": "string",
    "lowestPrice": 0,
    "description": "string",
    "images": [
      "string"
    ],
    "stores": [
      {
        "storeName": "string",
        "price": 0,
        "productUrl": "string",
        "lastUpdated": "2025-06-08T14:30:38.413Z"
      }
    ],
    "createdAt": "2025-06-08T14:30:38.413Z"
  }
}
```

## 📌 Redis API (가격 최신화 반영)
### 🔹 현재 가격 정보 조회 API

- EndPoint : `GET /api/v1/redis/get`
- Query Params : `?productId=1`

- Response

```json
string
```

### 🔹 현재 가격(쇼핑몰) 저장 API

- EndPoint : `POST /api/v1/redis/save`
- Query Params : `?productId=1&price=15000`

- Response

```json
string
```

## 📌 사용자 관련 API
### 🔹 사용자 상품 찜 제거 API

- EndPoint : `DELETE /api/v1/user/wishlist/{prodcutId}`
- Query Params : `?productId=1`
- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {}
}
```

### 🔹 사용자 찜 목록 리스트 API

- EndPoint : `GET /api/v1/user/wishlist`
- Query Params : `?page=0&size=10&sort=DESC`
- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {
    "totalPages": 0,
    "totalElements": 0,
    "size": 0,
    "content": [
      {
        "id": 0,
        "imageUrl": "string",
        "storeName": "string",
        "name": "string",
        "price": 0,
        "favoritedAt": "2025-06-08T14:37:32.758Z"
      }
    ],
    "number": 0,
    "sort": {
      "empty": true,
      "sorted": true,
      "unsorted": true
    },
    "pageable": {
      "offset": 0,
      "sort": {
        "empty": true,
        "sorted": true,
        "unsorted": true
      },
      "paged": true,
      "unpaged": true,
      "pageNumber": 0,
      "pageSize": 0
    },
    "numberOfElements": 0,
    "first": true,
    "last": true,
    "empty": true
  }
}
```

### 🔹 사용자 찜 등록 API

- EndPoint : `POST /api/v1/user/wishlist`
- Request

```json
{
  "productId": 0
}
```

- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {}
}
```

### 🔹 사용자별 쇼핑몰 선택 API

- EndPint : `POST /api/v1/user/{userId}/preferred-stores`
- Query Params : `?userId=1`
- Request

```json
{
  "storeIds": [
    0
  ]
}
```

- Response

```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {}
}
```

### 🔹 회원가입 API

- EndPoint : `POST /api/v1/user/public/signup`
- Request
    
```json
{
  "email": "string",
  "password": "stringst"
}
```
    
- Response
    
```json
{
  "result": {
    "resultCode": 0,
    "resultMessage": "string",
    "resultDescription": "string"
  },
  "data": {}
}
```
