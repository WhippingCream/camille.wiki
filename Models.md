## User Model

- kakaoName: 카카오 톡방 닉네임 (닉네임 외 정보는 개인정보로 속할 수도 있어서 수집X)
- kakaoThumb: 카카오 톡방 프로필 사진 Hashcode (닉네임 변경 시 본인 추적 보조용)
- 디스코드 톡방 정보
- clanBattleELO: 내전 ELO
- ~~포지션별 가중치가 들어가면 유용하게 쓰일듯?~~
  - ~~가장 많이 플레이하는 포지션을 1로 두고 나머지 포지션은 플레이 빈도 비율로 환산~~
  - ~~EX) [1, 0.6, 0.8, 0, 0]~~

## Summoner Model

롤 계정정보 (본캐, 부캐1, 부캐2 ... )

- userID: User Model ID
- code: 소환사ID
- name: 소환사명
- tier: 솔랭티어
- ...

## Party Model

- startsAt: 예약 시간 (Range 설정 가능해야 할까?)
- maxUser: 인원 수: 5 or 10

## User Party Relation Table

- userID: 참여한 유저(User Model ID)
- partyID: 참여된 파티(Party Model ID)

## ClanBattleLog Table

- redUserID1~5: 참여한 유저(User Model ID)
- blueUserID1~5: 참여한 유저(User Model ID)
- winner: (0: red, 1: blue)

## Learned Model

기존 가르치기 학습 데이터

- type: (0: 학습데이터, 1: Alias)
- key: 시동어
- value: 리액션