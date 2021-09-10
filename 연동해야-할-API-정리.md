# API 정리

서버 : [http://3.36.118.216:8080](http://3.36.118.216:8080/)

API 문서 : http://3.36.118.216:8080/swagger-ui.html

### Auth APIs

#### 1) 로그인

- oauth2/authorize/kakao
- oauth2/authorize/github
- oauth2/authorize/google



#### 2) 회원가입 (로그인 후 처리)

- 로그인 실패 : 

  - `http://localhost:3000/redirect?error={value}`

    위 경로로 리다이렉트 & 쿼리로 에러 내용 전달

- 기존 가입 정보가 있는 경우 : 

  - `http://localhost:3000/redirect?token={value}` 

    위 경로로 리다이렉트 & 쿼리로 토큰 발급

- 최초 로그인인 경우 : 

  - `http://localhost:3000/redirect/register?id={value}&image={value}`

    - 최초 로그인인 경우 위 경로로 리다이렉트
    - 쿼리로 유저 ID, 프로필 사진 경로 제공 (디코딩 필요)

  - **닉네임 입력** 시 `GET host:8080/api/nickname?nickname={value}` 로 **중복 여부** 먼저 검증 ! (중복 여부 검증 후에 form 전송할 수 있게 하기) 

  - 닉네임 입력은 **required** !

  - 닉네임 외의 폼 정보 입력 후 (optional) **가입하기** 버튼 클릭

    : `POST host:8080/api/user`, 데이터 형식은 swagger 참조

  - 가입 완료 시 `http://localhost:3000/redirect?token={value}` 로 리다이렉트 & 토큰 발급



#### 3) 인증

- 로그인 유지 (한 번 로그인한 유저는 일정 시간/조건 동안 로그인 상태가 유지되도록) (?)

- Room API 요청 시 로그인/회원가입 시 발급 받은 토큰을 다음과 같이 전송해야 함. 

  ```
  header: {
  	Authorization: `Bearer ${token}`
  }
  ```

  



---

### Room APIs

#### 1) Room 생성

`POST /room/create`

```
Room {
	title: "String",
	sub_title: "String",
	capacity: "String",
	category: "Array" 
	//PLAN DESIGN STUDY DEVELOP 
	//category 다중 선택 OK, 중복 X)
}
```

tilte 중복 여부 검증 -> 에러(중복) 발생 시 사용자에게 표시해주기

응답으로 roomId 반환될듯(예상)

title, capacity : required

sub_title, category : optional (sub_title은 기본값 설정해두기)



#### 2) Room 입장

`POST /room/enter`

```
UserRoom {
	userId: "String",
	roomId: "long"
}
```

해당 room의 현재 인원 < capacity인 경우에만 입장 

userId, roomId 검사 후 입장 



에러 처리 : 

- 인원이 꽉 찬 경우
- 이미 입장되어 있는 방인 경우 (해당 userID가 방 멤버로 존재)
- 존재하지 않는 방인 경우 (유저가 입장 요청하는 사이에 방이 사라짐)



#### 3) Room 퇴장

`POST /room/leave`

```
UserRoom {
	userId: "String",
	roomId: "long"
}
```

- 해당 room의 현재 인원 파악 & 퇴장 후 남는 인원이 없으면 방 삭제 (현재 인원 === 1 인 경우)



#### 4) Room List 조회

`GET /room?size={size}&page={pageNum}`

토큰 필요 X

Size : 한 번에 몇 개의 room을 받아올지 (room list length)

page: 0부터 시작. 

( ex: Page 0, size 5인 경우 room[0] ~ room[4] 까지 받아옴 )

데이터 순서 : 최근 생성 순으로

