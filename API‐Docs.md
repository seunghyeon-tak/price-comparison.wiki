# API 명세

이 프로젝트의 주요 API 목록입니다.

## 📌 사용자 관련 API
### 🔹 회원가입 API

- EndPoint : `POST /v1/user/signup`
- Request
    
```json
{
    "email": "test@test.com",
    "password": "hashed_password",
    "nickname": "커피먹는원숭이"
}
```
    
- Response
    
```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
    }
}
```

### 🔹 사용자 로그인 API (추가로 카카오 로그인 연동 필요 - OAuth 2.0 인증 방식 명시)

- EndPoint : `POST /v1/user/signin`
- Request
    
```json
{
    "email": "test@test.com",
    "password": "hashed_password",
}
```

- Response

```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
    }
}
```

### 🔹 사용자 카드정보 API

- EndPoint : `POST /v1/user/card`
- Request
    
```json
{
    "cards": [
        {
            "name": "삼성카드"
        },
        {
            "name": "신한카드"
        }
    ]
}
```

- Response

```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
    }
}
```

### 🔹 사용자 결제 카드 정보 수정 API

- EndPoint : `PATCH /v1/user/card`
- Request
    
```json
{
    "cards": [
        {
            "name": "삼성카드"
        }
    ]
}
```

- Response

```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
    }
}
```

### 🔹 사용자가 원하는 쇼핑몰을 선택 API

- EndPoint : `POST /v1/user/store/pick`
- Request
    
```json
{
    "pick": [
        "coupang",
        "11st",
        "auction",
        "naver"
    ]
}
```

- Response

```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
    }
}
```

### 🔹 사용자가 원하는 쇼핑몰 수정 API

- EndPoint : `PATCH /v1/user/store/pick`
- Request
    
```json
{
    "pick": [
        "coupang",
        "11st",
        "naver"
    ]
}
```

- Response

```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
    }
}
```

### 🔹 사용자 상품 찜 등록 API

- EndPoint : `POST /v1/user/choice`
- Request
    
```json
{
    "product_choice": [
        {
            "id": 1
        },
        {
            "id": 2
        }
    ]
}
```

- Response

```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
    }
}
```

### 🔹 사용자 상품 찜 리스트 API

- EndPoint : `GET /v1/user/choice`
- Response
    
```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
        "product_choice": [
            {
                "id": 1,
                "mini_image": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340",
                "category": "water",
                "store": "coupang",
                "name": "탐사수 생수",
                "price": 5500
            }
         ]
    }
}
```

### 🔹 사용자 상품 찜 수정 API

- EndPoint : `PATCH /v1/user/choice`
- Request
    
```json
{
    "product_choice": [
        {
            "category": "water",
            "store": "coupang"
        },
        {
            "category": "phone",
            "store": "naver"
        }
    ]
}
```

- Response

```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
    }
}
```

## 📌 상품 관련 API
### 🔹 상품 리스트 API

- EndPoint : `GET /v1/products`
- Query Params : `?category=water&store=coupang`
- Request
    
```json
{
    "category": "water",
    "store": "coupang"
}
```

- Response
    
```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
        "products": [
            {
                "images": [
                    {
                        "url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340"
                    },
                    {
                        "url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340"
                    }
                ],
                "category": "water",
                "store": "coupang",
                "name": "탐사수 생수",
                "price": 5500
            },
            {
                "images": [
                    {
                        "url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340"
                    },
                    {
                        "url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340"
                    }
                ],
                "category": "water",
                "store": "naver",
                "name": "삼다수",
                "price": 12000
            },
        ]
    }
}
```

### 🔹 상품 검색 API

- EndPoint : `GET /v1/products`
- Query Params : `?keyword=생수`
- Response
    
```json
{
    "result": [
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    ],
    "data": {
        "products": [
            {
                "images": [
                    {
                        "url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340"
                    },
                    {
                        "url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340"
                    }
                ],
                "category": "water",
                "store": "coupang",
                "name": "탐사수 생수",
                "price": 5500
            },
            {
                "images": [
                    {
                        "url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340"
                    },
                    {
                        "url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340"
                    }
                ],
                "category": "water",
                "store": "naver",
                "name": "삼다수",
                "price": 12000
            },
        ]
    }
}
```

### 🔹 상품 상세 API

- EndPoint : `GET /v1/products/4124`
- Response
    
```json
{
    "result": [
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    ],
    "data": {
        "id": 4124,
        "images": [
            {
                "url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340"
            },
            {
                "url": "https://search.pstatic.net/common/?src=https%3A%2F%2Fshopphinf.pstatic.net%2F20250214_273%2F1739529619352KvfPN_JPEG%2F92301581646781282_1190318866.jpeg&type=a340"
            }
        ],
            "category": "water",
            "store": "coupang",
            "name": "탐사수 생수",
            "price": 5500
    }
}
```

### 🔹 상품 삭제 API

- EndPoint : `DELETE /v1/product/4125`
- Request
    
```json
{
    "id": 4125
}
```

### 🔹 상품 가격 최신화 API (크롤링한 데이터로 상품들 최신화 시키기)

- EndPoint : `PUT /v1/product/4124`
- Request
    
```json
{
    "id": 4124
}
```
    
- Response
    
```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
        "price": 5000,
        "updated_at": "2025-03-02T12:00:00Z"
    }
}
```

### 🔹 상품 가격 떨어졌을때 알림 API (기존가 보다 떨어졌을때 알림보내기-웹 자체 알람 방법 있으면 그걸로 만약 어려우면 smtp로 이메일 알람으로 대체)

- EndPoint : `POST /v1/user/notification`
- Response
    
```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "success"
    },
    "data": {
        "product_id": 4124,
        "target_price": 5000,
        "alert_type": "email"  // or "push" or none
    }
}
```

### 🔹 상품 구매 API (쇼핑몰로 이동)

- EndPoint : `GET /v1/product/{id}/purchase`
- Query Params : `?store=coupang`
- Path Params : id (product_id)
- Response
    
```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "상품 구매 URL 조회 성공"
    },
    "data": {
        "product_id": 4124,
        "store": "coupang",
        "purchase_url": "https://coupang.com/product/4124"
    }
}
```
    
## 📌 크롤링 관련 API
### 🔹 전체 크롤링 실행 API (관리자 전용)

- EndPoint : `POST /v1/crawling/start`
- Request
    
```json
{
    "stores": ["coupang", "11st", "naver"]
}
```
    
- Response
    
```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "크롤링이 시작되었습니다."
    },
    "data": {
        "task_id": "abc12345"
    }
}
```

### 🔹 특정 상품 크롤링 API (온디맨드 크롤링) - 사용자가 요청한 상품만 실시간으로 크롤링해서 최신 가격을 업데이트

- EndPoint : `POST /v1/crawling/products`
- Request
    
```json
{
    "product_id": 4124
}
```
    
- Response
    
```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "상품 크롤링이 시작되었습니다."
    },
    "data": {
        "task_id": "xyz98765"
    }
}
```
    

### 🔹 크롤링 진행 상태 확인 API

- EndPoint : `GET /v1/crawling/status`
- Response
    
```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "현재 크롤링 상태 조회 성공"
    },
    "data": {
        "running": true,
        "last_executed": "2025-03-02T12:00:00Z",
        "last_success": "2025-03-02T11:50:00Z"
    }
}
```
    

### 🔹 크롤링 로그 조회 API

- EndPoint : `GET /v1/crawling/logs`
- Response
    
```json
{
    "result": {
        "result_code": 200,
        "result_message": "success",
        "result_description": "크롤링 로그 조회 성공"
    },
    "data": {
        "logs": [
            {
                "task_id": "abc12345",
                "store": "coupang",
                "status": "success",
                "executed_at": "2025-03-02T12:00:00Z"
            },
            {
                "task_id": "xyz98765",
                "store": "naver",
                "status": "failed",
                "executed_at": "2025-03-01T10:30:00Z"
            }
        ]
    }
}
```