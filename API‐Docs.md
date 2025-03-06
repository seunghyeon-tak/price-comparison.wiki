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