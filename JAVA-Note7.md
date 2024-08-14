# 객체지향프로그래밍 기초 Day7
## JAVA


### 1. 데이터 입출력 복습
예제 : [InputStream](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day07/InputStreamTest.java)

* 데이터 소스 (데이터의 근원)
> 키보드, 파일, 원격 컴퓨터 

> 데이터를 보내는 곳

* 데이터 Destination
> 파일, 모니터, 프린터, 메모리

> 데이터가 도착하는 곳

* 스트림
```
데이터 소스o ====> ㅇ프로그램ㅇ ====> ㅇ데이터 목적지
       (입력 스트림)        (출력 스트림)

ㅇ : 노드
```
* 클래스 변수
> InputStream 클래스 변수 -> in (ex) System.in.read(); -> 키보드 입력)

> PrintStream 클래스 변수 -> out/err (ex) System.out.write(); -> 콘솔 출력)



* 스트림 특징
> FIFO 구조 (First in First out)
 
> 단방향 (입력,출력 잘 구분)

> 스트림에 들어간 데이터가 처리되기 전에는 스트림을 사용하는 스레드는 블러킹에 빠진다

> 유연한 구조


* 바이트 기반 스트림 (1바이트 단위로 데이터가 이동)
> xxxOutputStream/InputStream

* 캐릭터 기반 스트림 (2바이트 단위로 데이터가 이동)
> xxxWriter/Reader



* 스트림안에 들어온 데이터를 그대로 내보내느냐, 아님 가공절차를 거친 뒤 내보내느냐.
```
>  Node Stream : 노드 스트림만이 데이터 소스에 직접 연결이 가능하다.
(가공 처리X)


>  Filter  Stream : 데이터 소스에 직접 연결이 불가능함 -> 데이터 소스에 직접 연결한 Node Stream을 가공하는 역할을 하는 스트림. 
따라서 노드 스트림과 연결해서 써야 함  (가공 처리O) 
=====> BufferedReader / BufferedWriter

기본 버퍼 크기 : 512바이트
버퍼가 다 쌓이면 한꺼번에 내보냄 ==> flush() : 버퍼가 다 차지 않아도 반환시켜줌.


> Brige Stream : 1바이트 데이터를 -> 2바이트로 변환시켜줌
==> OutputStreamWriter / InputStreamReader

ex) OutputStreamWriter osw = new OutputStreamWriter(System.out); // FileOut.java 콘솔 출력
```


* 객체를 네트워크를 통해 전송하거나 파일로 저장하고자 할 때 (스트림이 필요)
> ObjectOutputStream/ObjectInputStream

> import java.io.Serializable 필요


* DataInput/DataOutput
> 자료형대로 입출력



* 키보드 입력을 통한 데이터 입력은 Ctrl + c 나 Ctrl + d를 눌러 종료하면 -1을 반환함
```
-1 리턴

ex) int n = 0; 
while((n = System.in.read())!= -1) { }

> Ctrl + c 나 Ctrl + d를 누르면 -1을 반환하니까 그 전까지 무한반복
```

* 새로 파일을 만들 때 파일에 저장 할 떄  파일 이름쓰고, true 넣어줘야 파일에 덧붙이기가 가능함 (append 기능)
예제 : [새 파일 저장](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day07/FileOut.java)
```
ex) FileOutputStream fos = new FileOutputStream("result.txt", true);
```

* 파일 복사
예제 : [파일 복사](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day07/FileCopyAndConsoleOut.java)
```
String fileName = "cpy.txt"; // 복사할 새 파일
			
	FileReader fr = new FileReader("src\\day07\\FileOut.java"); // 기존 FileOut 자바 파일을 읽음
	BufferedReader br = new BufferedReader(fr); // fr을 br에 담았으니 br로 실행함. (효율성 올라감)
			
	FileWriter fw = new FileWriter(fileName); // fileName 변수(cpy.txt)에 데이터를 담음
	BufferedWriter bw = new BufferedWriter(fw); // fw를 bw에 담았으니 bw를 실행
			
	OutputStreamWriter osw = new OutputStreamWriter(System.out); // FileOut.java 파일을 콘솔로 출력
```

* 작업을 다하고 close()를 꼭 해줘야 메모리 부분에서 효율적임 
> close() : 작업을 종료


* File 클래스
> 사용법
```
File file = new File("경로")

ex) File file = new File("C:/Temp/file.txt");
     File file = new File("C:\\Temp\\file.txt");
```

* import java.nio. 안에 존재함

> exists() 메소드로 파일 존재 여부 boolean으로 반환 가능 (true/false)

* Files 클래스
예제 : [Files 클래스](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day07/FilesEx.java)
> Files 클래스는 정적 메소드로 구성되어 있기 때문에 File 클래스처럼 객체로 만들 필요 없음
```
ex) try {
		String data = " " + "id : winter\n" + "email : winter@mycompany.com\n" + "tel : 010-1234-1234";
			
		// Path 객체 생성
		Path path = Paths.get("C:\\temp\\userEx.txt"); // 파일 생성
			
		Files.writeString(Paths.get("C:\\\\temp\\\\userEx.txt"), data, Charset.forName("UTF-8")); // 파일에 쓰기
			
		System.out.println("파일 유형 : " + Files.probeContentType(path));
		System.out.println("파일 크기 : " + Files.size(path) + " bytes");
			
		String content = Files.readString(path, Charset.forName("UTF-8"));
		System.out.println(content);
			
			
	} catch(Exception e) {
		e.getStackTrace();
	}
```



### 2. 네트워크 입출력
예제 : 

* 네트워크
> 여러 컴퓨터들을 통신 회선으로 연결한 것

* LAN
> 가정, 회사, 건물, 특정 영역에 존재하는 컴퓨터를 연결한 것 

* WAN
> LAN을 연결한 것 = 인터넷

* 서버
> 서비스를 제공(response)하는 프로그램

* 클라이언트
> 서비스를 요청(request)하는 프로그램

* IP 주소
> 네트워크 어댑터(LAN 카드)마다 할당되는 컴퓨터의 고유한 주소

* IP주소 확인
> ipconfig (Window)

> ifconfig (MAC)

* Port 번호
> 운영체제가 관리하는 서버 프로그램의 연결 번호 

> 사용 가능 범위 0 ~ 65535 까지 (단 이미 정의된 포트 번호는 사용하면 안됨)

> 지정 포트
```
웹 서버 : 80

FTP : 21 

DMBS : 1521
...
```


### 3. 자바 네트워크 연결
예제 : 

* java.net 패키지 (import)

* InetAddress 사용
> InetAddress는 정적 메소드 -> new 키워드 필요X
예제 : [InetAddress](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day07/InetAddressEx.java)
```
getByName() : DNS에서 도메인 이름으로 등록된 단 하나의 대표 IP주소 반환
getAllByName() : 등록된 모든 IP주소를 반환

getLocalHost() : 자신의 IP주소 확인
getHostAddress() : IP 주소 확인 
```


* TCP / UDP
예제 : [서버](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day07/ServerEx.java)
[클라이언트](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day07/ClientEx.java)

> TCP (소켓 프로그램)
```
>  연결형 프로토콜 (ex)전화통신) -> 상호 연결이 되어야 함 -> 데이터 전송 속도 느림

>  신뢰성 O

> 서버가 응답(accept)하면 소켓 생성됨 (콜백)
```

> UDP
```
> 비연결형 프로토콜 (ex)우편물, 편지) -> 연결 요청 및 수락 과정X -> 데이터 전송 속도 빠름

> 신뢰성 X
```

* 클라이언트
> 소켓(클라이언트. 서버 쪽 둘 다 사용)만 구현하면 됨

> Socket 사용 ( 서버와 연결)
```
new Socket("자신의 IP주소", 연결할 서버의포트 번호);

ex) Socket socket;

socket = new Socket("localhost", 5555);
```

* 서버 (클라이언트와 통신을 위해 무조건 서버를 먼저 실행해야 함)
> 클라언트의 요청을 응답하면 -> 서버 소켓을 생성(서버 클래스)

> ServerSocket 사용 (서버 작동)
```
ServerSocket serverSoket = new ServerSocket(포트번호);

또는

ServerSocket serverSoket = new ServerSocket();
serverSocktet.bind( new InetSocketAddress("ip주소", 포트번호);
```



### 4. 스레드 (Thread)
예제 : [1:1 채팅 서버](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day07/ConsoleChatServer.java)
[1:1 채팅 클라이언트](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day07/ConsoleChatClient.java)

* 서버의 동시 요청 처리
> 일반적으로 서버는 다수의 클라이언트와 통신함

> 서버 : 동시 요청 받음 -> 요청을 개별 클라이언트로 보냄

* 시간이 오래 걸리는 작업에 사용됨 (데이터 입출력)
> 하나의 프로그램에서 또 다른 실행 프로그램을 만드는 것


* 스레드는 객체임

* 스레드는 run() 이라고 하는 메소드를 무조건 오버라이딩 해야함
> 스레드는 메소드가 run() 하나 있음
```
스레드는 외부에서 사용할 때 메소드 run()으로 호출 하는게 아니고
스레드.start로 시작해야 함 (스레드는 클래스임)
```
```
ex) Thread thread = new Thread() {
	@Override
	public void run() {
	// 스레드가 실행할 코드
	}
};
thread.start();
```

* 스레드 클래스가 가진 동작
```
> start() : 스레드 시작

> sleep(밀리세컨드 시간) : 매개변수 시간 동안 정지
// 1000이 1초임

> notify(), notifyAll() : 정지 상태 -> 대기 상태
```

* 스레드풀 (ExecutorService)
> 풀장이라고 생각할 것
```
> Thread를 10~20개 까지 만들어 놓음 (새로 생성 X)
(이미 만들어진 것을 사용) -> (대여 같은 느낌(쓰고 반납))
```

* 동기화 메소드 / 동기화 블록
> 스레드가 사용중인 객체를 다른 스레드가 사용/변경할 수 없게 함 (일반 메소드는 사용 가능)

> 선언
```
인스턴스와 정적 메소드에 synchronized 키워드 사용

동기화 블록
ex) public synchronized void method() {
	// 단 하나의 스레드만 실행하는 영역
}

동기화 메소드
public void method() {
	// 여러 스레드가 실행할 수 있는 영역

	synchronized(공유 객체) {
    }

}
```






### TIP
* 파일 경로를 넣을 때는 역슬래시를 2번 \\ 이나 슬래스 1번 / 을 써줘야 함
```
ex) FileReader fr = new FileReader("src\\day07\\FileOut.java");

ex) File file = new File("C:/Temp/file.txt");
```

* 이클립스 코드 정렬 시키기
```
원하는 부분 드래그 후 
Ctrl + Shift + F
```