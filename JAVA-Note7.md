# 객체지향프로그래밍 기초 Day7
## JAVA


### 1. 데이터 입출력 복습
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
> InputStream 클래스 변수 -> in

> PrintStream 클래스 변수 -> out/err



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
(따라서 노드 스트림과 연결해서 써야 함)  (가공 처리O)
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

* 










### TIP
* 