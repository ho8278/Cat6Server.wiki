
- 아이디와 비밀번호를 받아 로그인 성공 여부를 반환
  - Comment: 파라매터로 전달 받은  client_ID, client_password 로 유저 찾기
 - URL:
      - /login?client_ID=client_ID&client_password=client_password
  - Method: GET
  - Parameter: 
    - Required:
      - client_ID: String
      - client_password: String
    - Optional:
  - Result:
```
{
	"result": 200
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