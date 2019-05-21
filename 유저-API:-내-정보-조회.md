
- 회원 정보 조회
  - Comment: 현재 로그인한 회원 정보 조회
 - URL:
      - /showMyInfo
  - Method: GET
  - Parameter: 
    - Required:
    - Optional:
  - Result:
```
{
	"result": 200,
	"data": [
		{
			"client_ID": String,
			"client_password": String,
			"client_name": String,
                        "client_nickname": String,
                        "profile_picture": String
		}
	]
}

Fail
	"result": 100
```