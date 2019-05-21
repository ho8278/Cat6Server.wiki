- 파일 조회
  - Comment: 파라매터로 전달 받은  team_ID 로 해당 그룹의 파일 조회
 - URL:
      - /viewFiles?team_ID=team_ID
  - Method: GET
  - Parameter: 
    - Required:
      - chat_room_ID: String
    - Optional:
  - Result:
```
{
	"result": 200,
	"data": [
		{
			"file_name": String,
			"file_team_ID": String
		}
	]
}

Fail
	"result": 100
```