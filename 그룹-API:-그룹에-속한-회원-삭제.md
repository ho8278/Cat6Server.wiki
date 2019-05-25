- 그룹내 회원 삭제
  - Comment: 파라매터로 전달 받은 client_ID, team_ID 로 해당 그룹의 해당 회원 삭제
 - URL:
      - /deleteClientFromTeam?client_ID=client_ID&team_ID=team_ID
  - Method: DELETE
  - Parameter: 
    - Required:
      - client_ID: String
      - team_ID: String
    - Optional:
  - Result:
```
{
        "200"
}
```