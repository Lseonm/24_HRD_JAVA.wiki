# 객체지향프로그래밍 기초 Day6
## JAVA


### 1. 복습
예제 : [쇼핑몰 실행](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/ShopLauncher.java)
[쇼핑몰 메인](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/MyShop.java)
[인터페이스](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/IShop.java)
[유저](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/User.java)
[열거 결제수단](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/PayType.java)
[제품](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/Product.java)
[Smart TV](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/SmartTV.java)
[CellPhone](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/CellPhone.java)



### 2. 예외 처리
예제 : [계좌](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/AccountEx.java)
[사용자 예외](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/InsufficientException.java)

* 예외 
> 잘못된 사용 또는 코딩으로 인한 오류


* 예외 종류
> 일반 예외 (Exception) : 컴파일러가 예외 처리 코드 여부를 검사하는 예외 (일반 예외의 부모 : Exception)

> 실행 예외 (Runtime Exception) : 컴파일러가 예외 처리 코드 여부를 검사하지 않는 예외


* try - catch - finally
```
try {
 
  예외가 없을 시 실행됨

} catch { 

  예외 발생 시 실행됨 (catch 블록이 여러 개여도 하나만 실행됨)

} finally {

  예외 여부 상관없이 무조건 실행됨

} 
```
* try 입력 후 Ctrl + SpaceBar 하면 자동으로 try-catch문 완성됨

* throws
> 메소드 내부에서 예외 발생 시 throws 키워드 이용해 메소드를 호출한 곳(객체)으로 예외 떠넘기기

> 메소드 명 뒤에 사용
```
ex) public void withdraw(int money) throws InsufficientException { }
```


* throw
> 호출한 곳으로 예외를 떠넘길 때 코드 내부에 사용
```
> ex) if(balance < money) {
throw new InsufficientException("잔고 부족 : " + (money-balance) + "모자람");
}
```

* getMessage()를 통해 오류 내용 (message) 확인 가능

* io, 네트워크, DB는 무조건 예외 처리를 해야 함



### 3. 데이터 입출력
예제 : [데이터 쓰기](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/FileWriterEx.java)

[데이터 읽기](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/ReadEx.java)

[Input/Output](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day06/DataInOutStream.java)

* 입력 스트림 (InputStream | Reader) : 데이터가 들어옴

* 출력 스트림 (OutputSteam | Writer) : 데이터가 나감


```
> FileWriter -> 데이터 쓰기 (2바이트씩)  

> FileReader -> 파일 읽기 (2바이트씩)
```

* 1바이트 스트림 (동영상, 문자)
> Input/OutputStream : 이름 뒤에 Input/OutputStream을 붙여줌

* 2바이트 스트림
> Reader/Writer : 이름 뒤에 Reader/Writer를 붙여줌

* OutputStreamWriter
> 1바이트 파일 출력 시 파일이 깨지는 것을 막기 위해 2바이트로 바꿔서 출력 시켜줌



### 4. 보조 스트림 (많이씀)

*  DateInputStream
> 자료형 : 기본 자료형 사용 (String은 UTF())

> 매개변수 : X

> 변수명 : read + 기본자료형
```
ex) String readUTF()
```

*  DataOutputStream
> 자료형 : void

> 매개변수 : 해당 자료형 v 

> 변수명 : write + 기본자료형
```
ex) void writeUTF(String str)
```

* 선언
> 보조스트림 변수 = new 보조스트림(입력스트림);
```
InputStreamReader
-> 바이트 스트림을 문자 스트림으로 변환

BufferedInputStream / BufferedOutputStream
BufferedReader / BufferedWriter
-> 입출력 성능 향상

DataInputStream / DataOutputStream
-> 기본 타입 데이터 입출력

PrintStream, PrintWriter
-> 줄바꿈 처리 및 형식화된 문자열 출력

ObjectInputStream / ObjectOutputStream
-> 객체 입출력
```

* DataInputStream | DataOutputStream 은 한 쌍으로 구성되어야 함

* 보조 스트림은 체인처럼 또 다른 보조 스트림으로 구성할 수 있음
```
> 보조스트림2 변수 = new 보조스트림2 (보조스트림1)
```

* Buffered를 사용하면 실행 성능이 향상됨









***



### TIP
* 객체 지향 설계 원칙
> SOLID 원칙
```
단일 책임 원칙 (SRP) : 하나의 클래스는 하나의 책임을 갖는다.

개방-폐쇄 원칙 (OCP) : 확장에는 열려있고 수정에는 닫혀있는. 
(기존 코드 변경를 변경하지 않으면서 기능 추가 가능하도록 설계)

리스코프 치환 원칙 (LSP) : 하위 타입 객체는 상위 타입 객체에서 가능한 행위를 수행할 수 있어야 한다.
(즉, 상위 타입 객체를 하위 타입 객체로 대체하여도 정상적으로 동작해야 한다.)


인터페이스 분리 원칙 (ISP) : 인터페이스를 사용에 맞게 잘 분리해야 한다.
(인터페이스에 변경이 발생해도 다른 인터페이스는 영향을 받지 않도록 만드는 것)

의존관계 역전 원칙 (DIP) : 구체적인 클래스보다 인터페이스나 추상 클래스와 관계를 맺어라. 
(변화가 없는 것에 의존하라)
```

* 클래스 다이어그램
> 글자가 기울어져 있으면 추상 표현임

* 클래스 다이어그램 관계
```
빈 다이아몬드 : 집합 관계
빈 삼각형 : 상속 관계
실선 : 연관 관계
```

* io, 네트워크, DB는 무조건 예외 처리를 해야 함 (안하면 오류 뜸)

