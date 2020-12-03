# 2020.12.03 스크럼


## 김종원
|Question|Answer|
|:------:|------|
|어제 한 일|- 채널 생성 모달 완성 <br> - toggle button 구현<br> - recoil 적용|
|오늘 할 일|- 채팅 메시지 get api 구현 <br> - 채팅 메시지 컴포넌트 구현 <br>|
|하고싶은 말|- 코드 프리징 날입니다 화이팅! 😊|

## 류찬규
|Question|Answer|
|:------:|------|
|어제 한 일|- 채널 api 리팩토링 <br> - recoil 학습 <br> - service, controller 코드 분리 <br>|
|오늘 할 일|- 채팅방 초대 모달 구현<br>|

## 임채욱
|  Question  | Answer  |
|:------:|------|
| 어제 한 일 | - 로그아웃 api 구현 <br> - 워크스페이스 선택 페이지 구현 |
| 오늘 할 일 | - 워크스페이스 생성 페이지 구현 <br>|


## 정해야할 사항
- workspaceId는 URL에 포함
- workspaceUserInfo 저장할 방법
    - recoil을 사용하여 store.js에 저장하기
- request.js 개선
    - 현재는 respones를 통째로 반환하지만 data와 status만 반환하기
- 프론트 라우팅 경로
    - 루트 페이지(/) : 워크스페이스 선택화면(selectWorkspace)
    - /workspace/워크스페이스ID/채널ID : 채널 페이지, DM(channel type으로 구분될 예정)
    - /workspace/워크스페이스ID/threads : 스레드 페이지 (파일브라우저 등등)
- 404페이지 필요
- recoil 상태 관리
- Atom 디렉토리 정리
    - button 관련 Atom을 Button의 하위 디렉토리로 이동하기
    - card 관련 Atom을 Card의 하위 디렉토리로 이동하기
    - Image 관련 Atom을 Image의 하위 디렉토리로 이동하기

