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