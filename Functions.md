- [Model](Model)
# Services

## User Service

커뮤니티 멤버들의 관리를 위한 서비스

- 유저 생성: 디스코드 아이디 기준으로 자동 User Model 추가
- 롤 아이디 추가: 명령어를 통해 수동 User Model 업데이트 (40명 정도 되니 노가다 ㄱㄱ)
- 카카오 톡방정보 추가: 붐파고를 통해 가능하면 자동으로 User Model 업데이트 (A 유저가 디스코드에서 롤아이디를 등록하면 해당 롤아이디의 소환사 닉을 가진 톡방 멤버는 A 유저로 처리)
- 부캐닉으로 물어보면 본캐닉 알려주는 기능

## ELO Rating Service

- ELO 초기회: 최초 솔랭 데이터 기반으로 초기 ELO 설정
- 내전 데이터가 쌓일 때마다 승패를 반영하여 ELO 업데이트

## Team Matching Service

- ELO 기반 팀 분배 기능

## Reservation Service

- 파티 생성/삭제
- 파티 참가/탈퇴
- 파티 시간/인원 변경

## Learning Service

- 가르치기 신규/추가
- 가르치기 Alias
- 학습제거 id/all
- 학습내역 보기 (paging)

## RiotAPI Service

RiotAPI를 호츨하여 데이터를 읽어오는 서비스

- 소환사 닉네임 입력을 통한 User Model 업데이트
- 전적기록 스캔 기능 (정책 논의 필요)