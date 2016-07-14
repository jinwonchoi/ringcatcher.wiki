## ringMessageEditor/Viewer
### 0. work flow 개요

* 유저가 전화상대방 번호를 선택하여 보여주려는 메시지(텍스트 + 이미지 )를 작성하고 Server에 등록한다.
* Server에 이미지파일을 하나씩 등록하고 등록된 이미지의 url을 받는다. (REQ-A01)
* 전화상대방이 앱등록하지 않았으면 미등록자라는 에러로 처리한다.(RES-A02, 정상등록이면 RES-A01)
* 유저가 전화상대방 번호를 선택하여 보여주려는 메시지(텍스트 + 이미지 )를 작성하고 Server에 등록한다.(REQ-B01)
* 이때 이전 등록한 이력은 삭제된다.
* 전화상대방이 앱등록하지 않았으면 미등록자라는 에러로 처리한다.(RES-B02, 정상등록이면 RES-B01)
* 메시지등록이 완료되면 Server는 전화상대방에게 등록정보+jsonMessage를 통지한다.(via GCM)(NOT-B01)

### 메시지포맷인 jsonMessage 실제 예:

07-15 01:43:07.154 18409-20155/com.gencode.sampleapp D/com.gencode.ringcatcher.http.HttpIntentService: caller.registerMessage: jsonMessage={"message_to":"01055557777","ring_message":{"6:txt":"러추추렳ㅇㅊㅎㅊㅎㅇㅎㅇㅎㅊㅎ처","4:txt":"처춰렇추\nㅇㅎ러처퍼\nㅇㅎㅌ훛푸","1:img":"http:\/\/52.79.62.98:8080\/ringmedia\/20160715\/0244445555_01055557777_3yRNJS55.jpg;0.990000;0.990000","0:txt":"유우타터어ㅜ우우어","5:img":"http:\/\/52.79.62.98:8080\/ringmedia\/20160715\/0244445555_01055557777_Petv4GeK.jpg;0.990000;0.990000","3:img":"http:\/\/52.79.62.98:8080\/ringmedia\/20160715\/0244445555_01055557777_uUJliDOj.jpg;0.990000;0.990000","2:txt":"하핧ㅅㄷ소ㅡ파ㅓㅐㅗ새\nㅓㄹ러하ㅐㅅ러푸"},"message_from":"0244445555"}
07-15 01:43:07.164 18409-20155/com.gencode.sampleapp I/System.out: Encoded value: eyJtZXNzYWdlX3RvIjoiMDEwNTU1NTc3NzciLCJyaW5nX21lc3NhZ2UiOnsiNjp0eHQiOiLrn6zstpTstpTroLPjhYfjhYrjhY7jhYrjhY7jhYfjhY7jhYfjhY7jhYrjhY7sspgiLCI0OnR4dCI6IuyymOy2sOugh+y2lFxu44WH44WO65+s7LKY7Y28XG7jhYfjhY7jhYztm5vtkbgiLCIxOmltZyI6Imh0dHA6XC9cLzUyLjc5LjYyLjk4OjgwODBcL3JpbmdtZWRpYVwvMjAxNjA3MTVcLzAyNDQ0NDU1NTVfMDEwNTU1NTc3NzdfM3lSTkpTNTUuanBnOzAuOTkwMDAwOzAuOTkwMDAwIiwiMDp0eHQiOiLsnKDsmrDtg4DthLDslrTjhZzsmrDsmrDslrQiLCI1OmltZyI6Imh0dHA6XC9cLzUyLjc5LjYyLjk4OjgwODBcL3JpbmdtZWRpYVwvMjAxNjA3MTVcLzAyNDQ0NDU1NTVfMDEwNTU1NTc3NzdfUGV0djRHZUsuanBnOzAuOTkwMDAwOzAuOTkwMDAwIiwiMzppbWciOiJodHRwOlwvXC81Mi43OS42Mi45ODo4MDgwXC9yaW5nbWVkaWFcLzIwMTYwNzE1XC8wMjQ0NDQ1NTU1XzAxMDU1NTU3Nzc3X3VVSmxpRE9qLmpwZzswLjk5MDAwMDswLjk5MDAwMCIsIjI6dHh0Ijoi7ZWY7ZWn44WF44S37IaM44Wh7YyM44WT44WQ44WX7IOIXG7jhZPjhLnrn6ztlZjjhZDjhYXrn6ztkbgifSwibWVzc2FnZV9mcm9tIjoiMDI0NDQ0NTU1NSJ9


### REQ-A01 작성한  메시지의 이미지파일을 하나씩 등록
	한건씩만 등록.
	path : json/uploadImage
	  
	등록 정보 
	upfile: filename
	json:
	{"userNum":"010444448888"
	,"callingId":"asdfasdfo09asdfw23rfawefwaef"
	,"callingNum":"01066663333"
	,"callingName":"asdfasd"
	,"locale":"ko_KR"
	,"imageFileName":"234.mp3"
	} 
    내부적으로 파일명은 {callernum}_{rcv_num}_{random 자리}{.원래 확장자명}
	이미 등록된 내용/파일이 있으면 overwrite됨
	
	응답메시지
	* 정상등록: RES-A01
	  {"resultCode":"0001"
	  ,"resultMsg":"SUCCESS"
          ,"fileUrl": "....."}
	  
	* 전화상대방 등록정보없음: RES-A02 
	  {"resultCode":"1001"
	  ,"resultMsg":"Recepient not found"}
	  
	* 유저 등록정보없음: RES-A03
	  {"resultCode":"4003"
	  ,"resultMsg":"Invalid User Error"}
	* 오류 발생: RES-A11   --> 재시도
	  {"resultCode":"4001"
	  ,"resultMsg":"Unknown Error"}

### REQ-B01 작성한  메시지(text+img_url)을 등록
	path : json/registerMessage
	  
	등록 정보 
	json:
	{"userNum":"010444448888"
	,"callingId":"asdfasdfo09asdfw23rfawefwaef"
	,"callingNum":"01066663333"
	,"callingName":"asdfasd"
	,"locale":"ko_KR"
	,"jsonMessage":"....."
	} 
	
	응답메시지
	* 정상등록: RES-B01
	  {"resultCode":"0001"
	  ,"resultMsg":"SUCCESS"}
	  
	* 전화상대방 등록정보없음: RES-B02 
	  {"resultCode":"1001"
	  ,"resultMsg":"Recepient not found"}
	  
	* 유저 등록정보없음: RES-B03
	  {"resultCode":"4003"
	  ,"resultMsg":"Invalid User Error"}
	* 오류 발생: RES-B11   --> 재시도
	  {"resultCode":"4001"
	  ,"resultMsg":"Unknown Error"}

### NOT-001 전화상대방에게 등록 통지
	json:
	{"tokenId":"351345143234324"
	,"userNum":"010444448888"
	,"callingNum":"01066663333"
	,"jsonMessage":"..."
	}
