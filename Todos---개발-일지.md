~ 21 09 30

- [ ] 폰트 사이즈 반응형
- [x] 프로필 수정 모달 구현
- [x] Room 나가기 버튼 + 모달 구현
- [ ] 클라우드 업로드 기능 수정
- [x] 소셜 로그인 API 연동
- [x] 인증 (토큰 처리) Context 구현
- [x] Context API, reducer 적용
- [x] Agora API 그룹 콜 구현
- [ ] Room 리스트 조회, 무한 스크롤 처리
- [x] Room 생성 기능 API 연동
- [x] Room 입장 기능 API 연동
- [x] Room 퇴장 기능 API 연동

---

10/18월

- 음성 송출 표시 기능 :   
꼭 필요한 기능  
~~remote user publish / unpublish 할 때 user 객체 받아서  
{ uid: remoteTrack } 형태로 저장하기  
RoomMemberListView에서 uid값으로 접근해서 remoteTrack의 음성 송출 상태 알아내기 & 컴포넌트에 표시하기  
agora remoteAudioTrack api 자세한 파악 필요  
mute -> user unpublished event 발생  
unmute -> user published event 발생~~
swr 최고..
**=> 완료 (말하는 중인 유저 표시는 아직 X)**

- 무한스크롤 : SWRInfinite 사용  
어제 구현해봤는데 같은 방이 계속 불러와지는 에러 발생 
당장 급한 기능은 아니니까 나중에 구현해보기

- 클라우드 기능 :  
프로필 이미지 사진 저장용 s3가 연결되어있기 때문에 업로드는 어렵지 않을 것 같음 
swr 사용해서 실시간 업데이트하기 

- ~~보이스챗방에서 뒤로가기 / 페플 로고 클릭 등 페이지 벗어나려는 시도 ->  
브라우저 History api 알아보기  
pop 액션 (새로고침, 뒤로가기일 때) + pepple 로고 클릭 + 주소 변경 세 가지 처리해야 함..~~
주소 변경은 일단 놔두기

- 중복된 방 이름, capacity 초과 방 입장 시도 등 에러 메세지 띄우기

- 화면사이즈에 따른 반응형 레이아웃 구현하기 (배포 전 필수로 해야할 작업)  

- 방 입장 후 유저 리스트 업데이트 너무 느림