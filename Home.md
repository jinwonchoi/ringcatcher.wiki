Welcome to the ringcatcher wiki!

## ringcatcherTest
### 0. work flow 개요
* 유저가 처음 앱을 설치하면 유저정보를 Server에 등록한다.(REQ-A01)
* 이때 Server는 이미 등록한 유저이면 이전 이력을 삭제하고 새로 할것인지 질문한다.(RES-A02, 정상등록이면 RES-A01)
* 유저가 삭제를 원하면 다시 유저정보에 삭제=Y를 추가하여 등록한다.(REQ-A01)
* 유저가 삭제를 원하지 않으면 등록정보만 업데이트한다.(RES-A03)

* 이후 유저가 전화상대방 번호와 원하는 음원을 Server에 등록한다.(REQ-B01)
* Server는 음원명을 내부적 명명방식으로 바꾸고 등록한다. 
* 이때 이전 등록한 이력은 삭제된다.
* 전화상대방이 앱등록하지 않았으면 미등록자라고 유저에게 완료시 통지한다.(RES-B02, 정상등록이면 RES-B01)

* 음원등록이 완료되면 Server는 전화상대방에게 등록정보를 통지한다.(via GCM)(NOT-001)

* 전화상대방은 음원등록을 통지받으면 (내부적으로) Server에 접속해서 등록내용과 음원을 Down받는다.(REQ-C01, 있으면 RES-C01, 없으면 RES-C02)

* 유저가 앱재설치하면 이전이력을 내려받는다.(REQ-D01, 있으면 RES-D01, 없으면 RES-D02) 
* 이후 업데이트내용을 Down받는다.(REQ-C01, 있으면 RES-C01, 없으면 RES-C02)

### REQ-A01 앱으로 가입
	등록정보 폰번호
	path: /json/register
	{"userNum":"01044445555" 
	,"userId":"3453245234" <== 내부 생성
	,"userEmail":"jinnonspot@gmail.com" 
	,"recomId":"" 
	,"overwrite":"true|false" (default : false) }
	로직: 
	등록된 것이 없으면 일반 insert후 정상등록으로 응답
	if 등록된것이 있을때 
	  if overwrite=true이면
	   이전 등록정보/이력 모두 삭제(delete)
	  else
	   user_id만 등록/이력 모두 업데이트
	
	응답메시지
	* 정상등록: RES-A01
	{"resultCode":"0001" 
	,"resultMsg":"SUCCESS"} 

	* 이미 등록: RES-A02 
	{"resultCode":"1002" 
	,"resultMsg":"Already registered"}
	 
	* 등록정보 업데이트: RES-A03 
	{"resultCode":"0002" 
	,"resultMsg":"User info updated"}
	 * 오류 발생: RES-A11  --> 재시도
	{"resultCode":"4001" 
	,"resultMsg":"Unknown Error"}

	** 체크사항>
	- recom_id(추천자)값이 DB상에 없으면 오류발생없이 등록처리
	- 이미 등록된 것이 있을때 원래정보 유지하겠다고 하면 email인증할지 고려.
	  
### REQ-B01 폰북에서 친구/음원 지정등록
	한건씩만 등록.
	path : json/invite
	  
	등록 정보 
	upfile: filename
	json:
	{"userNum":"010444448888"
	,"callingId":"asdfasdfo09asdfw23rfawefwaef"
	,"callingNum":"01066663333"
	,"ringFileName":"234.mp3"
	,"locale":"ko_KR" |"en_US"
	} 
    내부적으로 파일명은 {callernum}_{rcv_num}{.원래 확장자명}
	이미 등록된 내용/파일이 있으면 overwrite됨
	
	응답메시지
	* 정상등록: RES-B01
	  {"resultCode":"0001"
	  ,"resultMsg":"SUCCESS"}
	  
	* 등록정보 업데이트: RES-B02 
	  {"resultCode":"0002"
	  ,"resultMsg":"Info updated"}
	  
	* 전화상대방 등록정보없음: RES-B03 
	  {"resultCode":"1001"
	  ,"resultMsg":"Recepient not found"}
	  
	* 유저 등록정보없음: RES-B04
	  {"resultCode":"4003"
	  ,"resultMsg":"Invalid User Error"}
	* 오류 발생: RES-B11   --> 재시도
	  {"resultCode":"4001"
	  ,"resultMsg":"Unknown Error"}

	  체크사항> 
	   - 친구가 가입자인지 확인
	    미가입이면 초대문자전송
		가입이면 등록내용을 통지한다.(NOT-001)
	파일이 내부이면 file명만 등록
	내부 파일명: internal_00001.mp3
	파일명 {callernum}_{rcv_num}.*
	파일경로 /home/file_repo/YYYYMMDD/...
	  --> insert/update ring_info
	  업로드한 파일은 파일명을 다음과 같이 변경

### NOT-001 전화상대방에게 등록 통지
	json:
	{"tokenId":"351345143234324"
	,"userNum":"010444448888"
	,"callingNum":"01066663333"
	,"ringFileName":"234.mp3"
	}
	  
### REQ-C01 음원등록 업데이트 
	 path : json/ringupdate
	{ "userId":"01042047792"
	, "userNum":"01042047792"}
	응답메시지
	* 정상등록: RES-C01
	 {"resultCode":"0001"
	,"CALLING_NUM":"callingNum"
	,"FILE_PATH":"filePath"
	,"resultMsg":"Sucess"
	,"updateList":["{"filePath":"/ringmedia/20160413/01055557777_010444448888.jpg"
	,"callingNum":"01055557777"}"]}
	* 유저 등록정보 없음: RES-C02 
	 {"resultCode":"4003"
	,"CALLING_NUM":"callingNum"
	,"FILE_PATH":"filePath"
	,"resultMsg":"Invalid User Error"
	,"updateList":[]}
	* 음원 등록정보 없음: RES-C03 
	 {"resultCode":"1005"
	,"CALLING_NUM":"callingNum"
	,"FILE_PATH":"filePath"
	,"resultMsg":"No Ring Update"
	,"updateList":[]}
	* 오류 발생: RES-C11   --> 재시도
	 {"resultCode":"4001"
	,"CALLING_NUM":"callingNum"
	,"FILE_PATH":"filePath"
	,"resultMsg":"Unknown Error"
	,"updateList":[]}

### 4. 기존정보 재다운로드
	path : json/ringcheckout
	{ "userId":"231434123412341"
	, "userNum":"01042047792"}

	응답메시지
	* 정상등록: RES-D01
	 {"resultCode":"0001"
	,"CALLING_NUM":"callingNum"
	,"FILE_PATH":"filePath"
	,"resultMsg":"Sucess"
	,"updateList":["{"filePath":"/ringmedia/20160413/01055557777_010444448888.jpg"
	,"callingNum":"01055557777"}"]}
	* 유저 등록정보 없음: RES-D02 
	 {"resultCode":"4003"
	,"CALLING_NUM":"callingNum"
	,"FILE_PATH":"filePath"
	,"resultMsg":"Invalid User Error"
	,"updateList":[]}
	* 음원 등록정보 없음: RES-D03 
	 {"resultCode":"1005"
	,"CALLING_NUM":"callingNum"
	,"FILE_PATH":"filePath"
	,"resultMsg":"No Ring Update"
	,"updateList":[]}
	* 오류 발생: RES-D11   --> 재시도
	 {"resultCode":"4001"
	,"CALLING_NUM":"callingNum"
	,"FILE_PATH":"filePath"
	,"resultMsg":"Unknown Error"
	,"updateList":[]}

	  