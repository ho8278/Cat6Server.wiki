
- 소속 그룹 조회
  - Comment: 파라매터로 전달 받은  team_ID 로 회원의 소속 채팅방 조회
 - URL:
      - /viewChatRooms?team_ID=team_ID
  - Method: GET
  - Parameter: 
    - Required:
              - team_ID: String
    - Optional:
  - Result:
```
{
	"result": 200,
	"data": [
		{
			"chat_room_ID": String,
                        "chat_room_name": String,
                        "participate_team_ID": String
		}
	]
}

Fail
        "result": 100
```