- 투표 조회
  - Comment: 파라매터로 전달 받은 chat_room_ID 로 해당 채팅방의 투표 목록 조회
 - URL:
      - /viewVotes?chat_room_ID=chat_room_ID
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
			"vote_ID": String,
                        "vote_title": String
                        "vote_start_date": String
                        "vote_end_date": String
                        "vote_duplicate": String
                        "vote_chat_room_ID": String
		}
	]
}

Fail
        "result": 100
```