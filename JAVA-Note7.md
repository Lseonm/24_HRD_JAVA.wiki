# 객체지향프로그래밍 기초 Day7
## JAVA


### 1. 데이터 입출력 복습
예제 : 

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
```
ex) FileOutputStream fos = new FileOutputStream("result.txt", true);
```

* 파일 복사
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



### 2. 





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