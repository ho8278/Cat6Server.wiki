- 파일 다운로드
  - Comment: 파라매터로 전달 받은 정보로 해당 그룹에 파일 등록
 - URL:
      - /downloadFile?{fileName:.+}
  - Method: GET
  - Parameter: 
    - Required:
      - fileName.fileType: String
    - Optional:
  - Result:
```
{
	file
}

Fail
```