
- 파일 등록
  - Comment: 파라매터로 전달 받은 정보로 해당 그룹에 파일 등록
 - URL:
      - /uploadFile?team_ID=team_ID
  - Method: Post
  - Parameter: 
    - Required:
      - team_ID: String
    - Optional:
  - Body:
      - file: form-data
  - Result:
```
{
	"data": [
		{
			"fileName": String,
			"fileDownloadUri": String,
			"fileType": String,
                        "size": int
		}
	]
}

Fail
```