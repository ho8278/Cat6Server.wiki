
- 회원 정보 조회
  - Comment: 파라매터로 전달 받은  client_ID 로 회원 정보 조회
 - URL:
      - /showClientInfo?client_ID=client_ID
  - Method: GET
  - Parameter: 
    - Required:
      - client_ID: String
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