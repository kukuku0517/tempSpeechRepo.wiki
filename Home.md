-	[x] data binding(mvvm)
-	[x] Custom View
-	[x] Mysql, realm database 선정기준
-	[x] 음성, 텍스트 db
-	[ ] Thread, ThreadPool
-	[ ] Pattern(factory, Singleton)
-	[ ] API 요청 중 녹음 정지 현상
-	[ ] 폴더관리 및 재생 UI
-	[ ] nearby

### Data binding

https://irrationnelle.azurewebsites.net/archives/2971(Data Binding)  
http://gun0912.tistory.com/71 (Data Binding example/ recyclerview)

-	장점
	-	코드 간결성 (butterKnife)
	-	자바 쪽 코드 직관적
-	code
	-	xml 에 layout, variable 선언
	-	xml이름 + Binding 으로 클래스 생성됨
	-	DatabindingUtil이용해서 binding 객체 생성
	-	binding 객체에 setVariableName
-	clickEvent
	-	activity::method
	-	(view)->hanlder.method(view)
	-	**두 방법의 차이?**

https://academy.realm.io/kr/posts/eric-maxwell-mvc-mvp-and-mvvm-on-android/(MVVM) - viewModel이 view에 종속되지 않는다.

### API 끊김 현상

-	현상 :  
	특정 조건에서 요청한 음성에 대한 인식결과가 나타나지 않음.  
	로그상 콜백이 오기전 요청이 두번 수행되었을때 나타나는것 같음.
-	원인 분석 :  
	SpeechService에서 mRequestObserver 객체가 단일 객체.  
	요청 보냄과 동시에 onNext로 final response가 오면 객체를 nullify해서 마지막 요청에 대한 콜백이 실행되지 않는 듯함.

-	해결 방안 :

	1.	단일 객체로 request수행. SingleUtterance(false)로 단일 객체로 수행.
	2.	**observer queue로 관리. (불확실)**

### CustomView  
 https://developer.android.com/training/custom-views/index.html

1.	View class 상속
2.	attrs - styleable 정의
3.	Click시 mode변수(preference)
	-	(EditText) WordRealm text 수정
	-	WordRealm focus 수정

### Realm

-	nosql이 key-value라 성능이 좀더 나음
-	join이 필요할땐 sql, depth-deep경우는 nosql

### DB - Realm사용

-	RecordRealm
	-	녹취 한 단위
	-	SentenceList
	-	태그 / Duration /
-	SenteceRealm
	-	음성인식 한 단위
	-	시작시간 / Focus?(recyclerview중 focus된 item)
-	WordRealm

	-	단어 한 단위
	-	text / focus /

-	SpeechService listener 콜백 후 result tokenize해서 wordlist - sentence - recordRealm에 저장

-	RealmUtil : 항상 transaction 안에 사용하기!

-	RealmRecyclerView

	-	사용하려 했다가 Realm 3.5에는 맞지않음
	-	RealmAdapter만 사용. RealmItem의 autoUpdate(**소스코드 읽어보기!**\)


###171015

-	recording as background SpeechService  
	https://stackoverflow.com/questions/34770881/running-bindservice-after-the-activity-is-destroyed

	-	run even after activity destroy  
		: start & bind activity

	-	call activity again later

		-	service exist check?

		-	service queue 관리?

	-	stop service on another activity
