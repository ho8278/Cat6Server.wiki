- 투표 조회
  - Comment: 파라매터로 전달 받은 vote_ID 로 해당 투표의 정보 조회(항목 포함)
 - URL:
      - /viewVoteInfo?vote_ID=vote_ID
  - Method: GET
  - Parameter: 
    - Required:
      - vote_ID: String
    - Optional:
  - Result:
```
{
    "result": 200,
    "data": {
        "vote": {
            "vote_ID": String
            "vote_title": String
            "vote_start_date": String
            "vote_end_date": String
            "vote_duplicate": String
            "vote_chat_room_ID": String
        },
        "vote_item": [
            {
                "vote_item_ID": String
                "vote_item_name": String
                "vote_item_vote_ID": String
                "number_of_vote": String
            }
        ]
    }
}

Fail
        "result": 100
```