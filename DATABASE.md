***
**회원** client table
- **client_ID** (회원ID) : VARCHAR(16) NOT NULL
***
- client_password (비밀번호) : VARCHAR(16) NOT NULL
- client_name (이름) :  VARCHAR(16) NOT NULL
- client_nickname (닉네임) :  VARCHAR(16) NOT NULL
- profile_picture (프로필사진링크) :  VARCHAR(100)
***
**그룹** team table
- **team_ID** (그룹ID) :  VARCHAR(16) NOT NULL
***
- team_name (그룹명) :  VARCHAR(32) NOT NULL
***
**채팅방** chat_room table
- **chat_room_ID** (채팅방ID) :  VARCHAR(16) NOT NULL
***
- chat_room_name (채팅방명) :  VARCHAR(32) NOT NULL
***
**공지** notice table
- **notice_ID** (공지ID) : VARCHAR(32) NOT NULL
***
- notice_contents (공지내용) : VARCHAR(100) NOT NULL
***
**파일** file table
- **file_link** (파일 링크) : VARCHAR(100) NOT NULL
***
- file_date (올린 날짜) : DATETIME NOT NULL
***
**투표** vote table
- **vote_title** (투표 제목) : VARCHAR(32) NOT NULL
***
- vote_start_date (투표 시작 날짜) : DATETIME NOT NULL
- vote_end_date (투표 종료 날짜) : DATETIME NOT NULL
- vote_duplicate (중복 투표 여부) : BOOL NOT NULL
***
**투표 항목** vote_item table
- **vote_item_name** (투표 항목 이름) : VARCHAR(32) NOT NULL
***
- number_of_votes (득표수) : VARCHAR(8) NOT NULL