- 파일 다운로드
  - Comment: 파라매터로 전달 받은 정보로 파일 다운로드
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