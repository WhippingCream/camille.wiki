# Functions

## Model

### User Model

- kakaoName: 카카오 톡방 닉네임 (닉네임 외 정보는 개인정보로 속할 수도 있어서 수집X)
- kakaoThumb: 카카오 톡방 프로필 사진 Hashcode (닉네임 변경 시 본인 추적 보조용)
- 디스코드 톡방 정보
- clanBattleELO: 내전 ELO
- ~~포지션별 가중치가 들어가면 유용하게 쓰일듯?~~
  - ~~가장 많이 플레이하는 포지션을 1로 두고 나머지 포지션은 플레이 빈도 비율로 환산~~
  - ~~EX) [1, 0.6, 0.8, 0, 0]~~

### Summoner Model

롤 계정정보 (본캐, 부캐1, 부캐2 ... )

- userID: User Model ID
- code: 소환사ID
- name: 소환사명
- tier: 솔랭티어
- ...

### Party Model

- startsAt: 예약 시간 (Range 설정 가능해야 할까?)
- maxUser: 인원 수: 5 or 10

### User Party Relation Table

- userID: 참여한 유저(User Model ID)
- partyID: 참여된 파티(Party Model ID)

### ClanBattleLog Table

- redUserID1~5: 참여한 유저(User Model ID)
- blueUserID1~5: 참여한 유저(User Model ID)
- winner: (0: red, 1: blue)

### Learned Model

기존 가르치기 학습 데이터

- type: (0: 학습데이터, 1: Alias)
- key: 시동어
- value: 리액션

## Services

### User Service

커뮤니티 멤버들의 관리를 위한 서비스

- 유저 생성: 디스코드 아이디 기준으로 자동 User Model 추가
- 롤 아이디 추가: 명령어를 통해 수동 User Model 업데이트 (40명 정도 되니 노가다 ㄱㄱ)
- 카카오 톡방정보 추가: 붐파고를 통해 가능하면 자동으로 User Model 업데이트 (A 유저가 디스코드에서 롤아이디를 등록하면 해당 롤아이디의 소환사 닉을 가진 톡방 멤버는 A 유저로 처리)
- 부캐닉으로 물어보면 본캐닉 알려주는 기능

### ELO Rating Service

- ELO 초기회: 최초 솔랭 데이터 기반으로 초기 ELO 설정
- 내전 데이터가 쌓일 때마다 승패를 반영하여 ELO 업데이트

### Team Matching Service

- ELO 기반 팀 분배 기능

### Reservation Service

- 파티 생성/삭제
- 파티 참가/탈퇴
- 파티 시간/인원 변경

### Learning Service

- 가르치기 신규/추가
- 가르치기 Alias
- 학습제거 id/all
- 학습내역 보기 (paging)

### RiotAPI Service

RiotAPI를 호츨하여 데이터를 읽어오는 서비스

- 소환사 닉네임 입력을 통한 User Model 업데이트
- 전적기록 스캔 기능 (정책 논의 필요)