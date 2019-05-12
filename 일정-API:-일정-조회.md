
- 일정 정보 조회
  - Comment: 파라매터로 전달 받은 team_ID 로 해당 그룹의 일정 정보 조회
 - URL:
      - /viewSchedules?team_ID=team_ID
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
			"schedule_ID": String,
			"schedule_start_date": Date,
			"schedule_end_date": Date,
                        "schedule_contents": String,
                        "schedule_team_ID": String
		}
	]
}

Fail
	"result": 100
```