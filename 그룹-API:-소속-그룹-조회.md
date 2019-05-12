
- 소속 그룹 조회
  - Comment: 파라매터로 전달 받은  client_ID 로 회원의 소속 그룹 조회
 - URL:
      - /viewTeams?client_ID=client_ID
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
			"team_ID": String,
                        "team_name": String
		}
	]
}

Fail
        "result": 100
```