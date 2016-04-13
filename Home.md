Welcome to the ringcatcher wiki!

## ringcatcherTest
### 0. work flow 개요
* 유저가 처음 앱을 설치하면 유저정보를 Server에 등록한다.(REQ-A01)
* 이때 Server는 이미 등록한 유저이면 이전 이력을 삭제하고 새로 할것인지 질문한다.(RES-A02, 정상등록이면 RES-A01)
* 유저가 삭제를 원하면 다시 유저정보에 삭제=Y를 추가하여 등록한다.(REQ-A01)
* 유저가 삭제를 원하지 않으면 등록정보만 업데이트한다.(RES-A03)

> 이후 유저가 전화상대방 번호와 원하는 음원을 Server에 등록한다.(REQ-B01)
> Server는 음원명을 내부적 명명방식으로 바꾸고 등록한다. 
> 이때 이전 등록한 이력은 삭제된다.
> 전화상대방이 앱등록하지 않았으면 미등록자라고 유저에게 완료시 통지한다.(RES-B02, 정상등록이면 RES-B01)

> 음원등록이 완료되면 Server는 전화상대방에게 등록정보를 통지한다.(via GCM)(NOT-001)

> 전화상대방은 음원등록을 통지받으면 (내부적으로) Server에 접속해서 등록내용과 음원을 Down받는다.(REQ-C01, 있으면 RES-C01, 없으면 RES-C02)

> 유저가 앱재설치하면 이전이력을 내려받는다.(REQ-D01, 있으면 RES-D01, 없으면 RES-D02) 
> 이후 업데이트내용을 Down받는다.(REQ-C01, 있으면 RES-C01, 없으면 RES-C02)

### 1 앱으로 가입
	등록정보 폰번호
	path: /json/register
	{ "user_id":"3453245234" <== timestamp로 아이디를 생성 
	,"user_num":"01044445555" 
	,"user_email":"jinnonspot@gmail.com" 
	,"recom_id":"" 
	,"overwrite":"true|false" (default : false) }

	return OK 
	{"resultCode":"0001" 
	,"regId":"23413241234123" 
	,"resultMsg":"SUCCESS"} 

	return already registered 
	{"resultCode":"1002" 
	,"regId":"23413241234123" 
	,"resultMsg":"Already registered"}
	 
	return error 
	{"resultCode":"4001" 
	,"regId":"" 
	,"resultMsg":"Unknown Error"}

		** 체크사항>
	  - 추천자 있는지 확인--> 없으면 에러. 추천자 없이 등록하도록 유도
	  - 기등록여부 --> 기존 정보 유지할건지 물음. 기존 정보유지는 email인증 후.
	  - 등록정보 다운로드
		 -기존 정보 재 다운로드
		 -대기 정보 다운로드


    ** 체크사항>
  - 추천자 있는지 확인--> 없으면 에러. 추천자 없이 등록하도록 유도
  - 기등록여부 --> 기존 정보 유지할건지 물음. 기존 정보유지는 email인증 후.
  - 등록정보 다운로드
     -기존 정보 재 다운로드
     -대기 정보 다운로드

	  
### 2. 폰북에서 친구초대
	  친구를 선택하고 각각 벨소리를 지정한다.
	  path : json/invite
	  
	등록 정보 
	upfile: filename
	json:
	{"userNum":"010444448888"
	,"callingId":"2134129p3481"
	,"callingNum":"01066663333"
	,"ringFileName":"234.mp3"
	} 
	
	String userNum;
	String callingId;
	String callingNum;
	String ringFileName;
	
	return OK
	  {"resultCode":"0001"
	  ,"resultMsg":"SUCCESS"}
	return already registered
	  {"resultCode":"4002"
	  ,"resultMsg":"Error in File upload"}
	return error
	  {"resultCode":"4001"
	  ,"regId":""
	  ,"resultMsg":"Unknown Error"}


	 한 건씩 등록하고 친구에게 어플 초대문자를 보낸다.
	  체크사항> 
	   - 친구가 가입자인지 확인
	    미가입이면 초대문자전송
		가입이면 다음단계	
	파일이 내부이면 file명만 등록
	내부 파일명: internal_00001.mp3
	파일명 {callernum}_{rcv_num}.*
	파일경로 /home/file_repo/YYYYMMDD/...
	  --> insert/update ring_info
	  업로드한 파일은 파일명을 다음과 같이 변경
	  
### 3. 대기중인 링정보 체크 및 다운로드
	 path : json/ringupdate
	{ "user_id":"01042047792"
	, "user_num":"01042047792"}
	return OK
	{"updateMap":{"01066663333":"\/home\/jinnon\/file_repo\/\/20160402\/01066663333_010444448888.jpg"},"resultCode":"0001","resultMsg":"Sucess"}
	return No data
	{"updateMap":{},"resultCode":"1003","resultMsg":"No Ring Update"}
	return error
	{"updateMap":{},"resultCode":"4001","resultMsg":"Unknown Error"}

### 4. 기존정보 재다운로드
	path : json/ringcheckout
			
	{"act_type":"ring_chekout"
	, "user_id":"231434123412341"
	, "user_num":"01042047792"}

	{"act_res":"OK"
	,["buddy_num":"01055556666","file_url":"http://afdsasd...."]}  
	  