- 굵은 문자 => 슈퍼키
- "~"로 시작 => 외래키
***
**회원** client table
- **client_ID** (회원ID) : VARCHAR(16) NOT NULL
- client_password (비밀번호) : VARCHAR(16) NOT NULL
- client_name (이름) :  VARCHAR(16) NOT NULL
- client_nickname (닉네임) :  VARCHAR(16) NOT NULL
- profile_picture (프로필사진링크) :  VARCHAR(100)
***
**그룹** team table
- **team_ID** (그룹ID) :  VARCHAR(32) NOT NULL
- team_name (그룹명) :  VARCHAR(32) NOT NULL
***
**채팅방** chat_room table
- **chat_room_ID** (채팅방ID) :  VARCHAR(32) NOT NULL
- chat_room_name (채팅방명) :  VARCHAR(32) NOT NULL
- ~ participate_chat_room_ID (소속 그룹 ID) : VARCHAR(32) NOT NULL
***
**공지** notice table
- **notice_ID** (공지ID) : VARCHAR(32) NOT NULL
- notice_contents (공지내용) : VARCHAR(100) NOT NULL
- ~ notice_team_ID (공지가 속한 그룹 ID)
***
**파일** file table
- **file_link** (파일 링크) : VARCHAR(100) NOT NULL
- file_date (올린 날짜) : DATETIME NOT NULL
- ~ file_chat_room_ID (파일이 속한 채팅방 ID)
***
**투표** vote table
- **vote_ID** (투표 ID) : VARCHAR(45) NOT NULL
- vote_title (투표 제목) : VARCHAR(32) NOT NULL
- vote_start_date (투표 시작 날짜) : DATETIME NOT NULL
- vote_end_date (투표 종료 날짜) : DATETIME NOT NULL
- vote_duplicate (중복 투표 여부) : BOOLEAN(TINYINT(1)) NOT NULL
- ~ vote_chat_room_ID (투표가 속한 채팅방 ID)
***
**투표 항목** vote_item table
- **vote_item_name** (투표 항목 이름) : VARCHAR(32) NOT NULL
- number_of_votes (득표수) : VARCHAR(8) NOT NULL
- ~ vote_item_vote_ID (투표 항목이 속한 투표 ID)
***
**그룹일정** schedule table
- **schedule_ID** (그룹일정 ID) : VARCHAR(32) NOT NULL
- schedule_date (날짜) : DATETIME NOT NULL
- schedule_title (일정 제목) : VARCHAR(45) NOT NULL
- schedule_contents (일정 내용) : VARCHAR(255) NOT NULL
- ~ schedule_team_ID (일정이 속한 그룹 ID)
***
**소속그룹** participate_client_team table (관계 테이블)
- ~ participate_client_ID (소속 회원 ID) : VARCHAR(16) NOT NULL
- ~ participate_team_ID (해당 그룹 ID) : VARCHAR(32) NOT NULL
***
**소속채팅방** participate_client_chat_room table (관계 테이블)
- ~ participate_client_ID (소속 회원 ID) : VARCHAR(16) NOT NULL
- ~ participate_chat_room_ID (해당 채팅방 ID) : VARCHAR(32) NOT NULL