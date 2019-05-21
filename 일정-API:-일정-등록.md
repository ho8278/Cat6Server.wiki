
- 일정 정보를 받아 해당 그룹의 일정 등록
  - Comment:
 - URL:
      - /setSchedule?schedule_start_date=schedule_start_date&schedule_end_date=schedule_end_date&schedule_contents=schedule_contents&schedule_team_ID=schedule_team_ID
  - Method: POST
  - Parameter: 
    - Required:
      - schedule_start_date: Date
      - schedule_end_date: Date
      - schedule_contents: String
      - schedule_team_ID: String //해당하는 그룹의 ID
    - Optional:
  - Result:
```
{
        schedule_ID: String
}
```