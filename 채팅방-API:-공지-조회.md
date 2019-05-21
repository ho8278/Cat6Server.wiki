 - Comment: 파라매터로 전달 받은  chat_room_ID로 해당 채팅방의 공지 조회
 - URL:
      - /viewNotice?chat_room_ID=chat_room_ID
  - Parameter: 
    - Required:
    - Optional:
  - Result:
```
{
	"result": 200,
	"data": [
		{
                        "notice_ID": String,
			"notice_contents": String,
                        "notice_chat_room_ID": String
		}
	]
}

Fail
        "result": 100
```