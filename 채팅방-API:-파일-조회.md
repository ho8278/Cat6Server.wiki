- 파일 조회
  - Comment: 파라매터로 전달 받은  chat_room_ID 로 해당 채팅방의 파일 조회
 - URL:
      - /viewFiles?chat_room_ID=chat_room_ID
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
			"file_link": String,
			"file_name": String,
			"file_chat_room_ID": String
		}
	]
}

Fail
	"result": 100
```