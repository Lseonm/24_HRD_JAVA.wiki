# 객체지향프로그래밍 기초 Day1
## JAVA

### 이클립스 단축키
* Ctrl + n : 새로 만들기

* sysout + (Ctrl + SpaceBar) + Enter : 출력문

* Ctrl + F11 : 실행

* Alt + 방향키 : 해당 줄 위치 이동

* Alt + Shift + R : Rename

* 원하는 부분 드래그 후 Ctrl + Shift + F : 이클립스 코드 정렬 시키기

***


### 교수님 JAVA 참고자료
https://github.com/heegyun?tab=repositories
***


### 1. 자바 환경설정
https://www.oracle.com/kr/java/technologies/downloads/#jdk22-windows (오라클 JDK22 다운로드)

https://www.eclipse.org/downloads/ (이클립스 다운로드)



###  2. JAVA 기본
예제 : [Ex01](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day01/Hello.java)

* Programming
> 자바는 대.소문자 구분함

> 한 줄 주석 : //

> 여러 줄 주석 : /*  */

> Doc주석 : /** (엔터)

> 개행 : \n (print문에서 사용)

> 띄어쓰기 : \t



* 자바 선언 순서
> 패키지 -> (import) -> 클래스 -> 메소드

* Class
> 클래스 명 : 첫 글자는 대문자

> Spuerclass : 최상위 부모 클래스

* Package
> 클래스들을 묶어 놓은 단위


* Method
> 역할 = 함수





### 3. 변수 1
예제 : [Ex02](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day01/VarTest1.java)

* 메모리 주소를 기억하기 어려워 변수로 라벨을 붙여 기억하기 쉽게 만듬

* 변수 선언
> 변수 형태 : 자료형 + 변수명 + 대입 ex) int x = 1; => 정수형 변수 x에 1을 대입 

> 변수명은 문자나 _로 시작함 (숫자 X)

* 자료형의 타입과 메모리 크기 정도는 알아두면 좋음

* 실수형 타입중 float은 대입 값 자체에 f(F)를 붙여줘야 함 (double은 디폴트라 대입 값만 쓰면 됨)
> ex) float weight = 77.3f;

* 자료형은 크게 기본형(int, String 등)과 참조형(new String, interface 등)으로 나뉨


### 4. 변수 2
예제
[Ex03](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day01/VarTest2.java)
[Ex04](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day01/VarTest3.java)

* 자료형 = 데이터 타입 => 같은 뜻임


* 자료형 크기 순
> byte < short, char < int < long < float < double

* 자동 타입 변환 
> 메모리 크기가 큰 타입에 작은 타입을 대입 시키면 자동으로 타입 변환이 이루어짐

* 강제 타입 변환
> 메모리 크기가 작은 타입에 큰 타입을 대입 시키려면 대입 값 앞에 (작은 값 자료형) 넣어줘야 함 ex) byte byteValue = (byte) intValue; 

* Integer.parseInt("")
> 문자열(숫자)을 정수형으로 타입을 바꿔줌


### 5. 입력 함수 Scanner
예제
[Ex05](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day01/VarTest4.java)
[Ex06](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day01/VarTest5.java)

* Scanner 함수를 사용하기 위해서 import 먼저 해줘야 함
> import java.util.Scanner; 

* 객체 생성
> 참조형 변수 선언 방식처럼 선언하면 됨 => Scanner 객체명 = new Scanner(System.in);

* 문자열 입력 받아 대입하기
> nextLine(); 이나 next(); 

* 숫자 입력 받아 대입하기
> 정수형 : nextInt();

> 실수형 : nextDouble(); nextFloat(); 

* 문자열을 비교할 때는 equals 함수를 사용해야 함 (== 비교 X)



***

### TIP
* Gmail 개인용 말고 개발자용 하나 있는게 좋음

* 영타 연습 (적어도 200타 이상)

* 드라이브 파일 정리

* 프로그래머스 (채용 정보, 요구 기술 스택, 코딩 테스트 등)
> 웹 풀스택 개발자 기본 : 자바, 스프링, 자바스크립트

* CodeUp (코딩 테스트 등)

* 개발자용 폰트 (가독성 향상)
> https://github.com/naver/d2codingfont (D2 Conding Font)