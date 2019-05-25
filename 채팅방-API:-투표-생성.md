- 투표 생성
  - Comment: 파라매터로 전달 받은  정보로 투표 생성(ID는 자동 생성)
 - URL:
      - /createVote?vote_title=vote_title&vote_start_date=vote_start_date&vote_end_date=vote_end_date&vote_duplicate=vote_duplicate&chat_room_ID=chat_room_ID
  - Method: Post
  - Parameter: 
    - Required:
      - vote_title: String
      - vote_start_date: String
      - vote_end_date: String
      - vote_duplicate: String
      - chat_room_ID: String
    - Optional:
  - Result:
```
{
        vote_ID: String
}
```