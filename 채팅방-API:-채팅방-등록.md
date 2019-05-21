
- 채팅방 정보를 받아 해당 그룹에 채팅방 등록
  - Comment:
 - URL:
      - /createChatRoom?chat_room_name=chat_room_name&team_ID=team_ID
  - Method: POST
  - Parameter: 
    - Required:
      - chat_room_name: String
      - team_ID: String //해당하는 그룹의 ID
    - Optional:
  - Result:
```
{
        chat_room_ID: String
}
```