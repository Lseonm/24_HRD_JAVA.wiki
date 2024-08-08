# 객체지향프로그래밍 기초 Day2
## JAVA

### 1. 조건문
if 예제 : [Ex1](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/IfExam.java)
[Ex2](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/IfExam2.java)

* 조건 하나 : if문

* 조건 참 거짓 : if ~ else문

* 조건 여러 개 : if ~ else if ~ else if .. else문  


  * if(조건식),else if(조건식)에 올 수 있는 값

> true/false 값을 산출할 수 있는 비교 연산자를 이용한 연산식

> boolean 변수


* switch case문
> 변수 값과 동일한 값을 갖는 case를 찾아서 실행

> 변수 값과 동일한 값을 갖는 case가 없으면 default 실행

> break문이 없으면 변수 값과 동일한 case부터 default까지 계속 실행됨


### 2. 반복문
for문 예제 : [Ex3](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/ForExam1.java)
[Ex4](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/ForExam2.java)
[Ex5](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/Game2.java)

while 예제 : [Ex6](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/WhileExam1.java)
[Ex7](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/WhileExam2.java)
[Ex8](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/game1.java)

do while 예제 : [Ex9](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/DoWhileExam.java)


* for 반복문
> for(초기값; 조건식; 증감식)으로 구성 => ex) for(int i=0; i<10; i++) { }


* while 문
> for문과 달리 while(조건식)이 들어오기 전에 초기값이 선언되어야 함

* do ~ while 문
> 무조건 한 번 실행한 후 while(조건식)이 실행됨 (마찬가지로 초기값이 먼저 선언되어야 함)


### 3. Random 함수
예제 : [Ex10](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/RandomExam.java)
* 임의의 수를 생성하고 수를 다루는 내장 객체
> 객체 생성은 참조형 변수 생성 방식과 같음 => new 키워드

> ex) Random rand = new Random();

* nextint() 안의 매개변수에 들어갈 수는 인덱스 값 0부터 들어감
> ex) rand.nextInt(4) => 0~3 까지, rand.nextInt(45) + 1 => 1 ~ 45 까지


### 4. 구조적 설계
* 참조 타입은 메모리 영역의 heap메모리(동적 메모리)를 사용함
> 참조 타입은 heap메모리에 번지를 참조함 (포인터 개념)

* Stack 메모리 영역 : 지역 변수가 저장됨
* heap 메모리(주소) 영역 : 클래스, 배열 타입, 열거 타입, 인터페이스가 저장됨
> 같은 클래스를 두 번 생성해도 heap 영역에 서로 다른 곳에 새로 생성됨 (서로 번지가 다르기 때문에 둘은 같지 않음)

* String 같은 경우는 기본 타입과 참조 타입 모두 사용할 수 있음
> ex) 기본 타입 : String st = "기본 타입";

> ex) 참조 타입 : String st = new String("참조 타입");


### 5. 함수
* 변수의 길이 확인 : .length()

* 문자열에서 인덱스의 문자 추출 : .charAt(인덱스 번호)

* 문자열 대체 : .replace("바꿀 문자열", "대체 문자열")

* 문자열 잘라내기
> .subString(위치) => 위치 ~ 끝까지

> .subString(위치1,위치2) => 위치1 ~ 위치2 앞까지 

* 문자열에서 특정 문자열의 위치 반환 : indexOf("찾을 문자열")


### 6. 배열
예제 : [Ex11](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/RefType.java)
* 배열 선언
> 자료형[] 변수; (이게 일반적)

> 자료형 변수[];

* 배열과 for문은 대부분 같이 사용됨
> for문의 조건식에서 배열의 길이만큼 사용하려면 배열의 변수.length를 하면 됨






***

### TIP
* 논리 연산자를 잘 이용하면 코드를 단순화 시킬 수 있음

> 내가 짠 코드

`

	if((MY == 1) && (PC == 2)) {
			System.out.println("MY 패배 | PC 승리");
		}else if((MY == 1) && (PC == 3)) {
				System.out.println("MY 승리 | PC 패배");
			}
	
	if((MY == 2) && (PC == 1)) {
			System.out.println("MY 승리 | PC 패배");
		}else if((MY == 2) && (PC == 3)) {
				System.out.println("MY 패배 | PC 승리");
			}
	
	if((MY == 3) && (PC == 1)) {
			System.out.println("MY 패배 | PC 승리");
		}else if((MY == 3) && (PC == 2)) {
				System.out.println("MY 승리 | PC 패배");
			} 
`

> 교수님이 짜신 코드

`

	if((MY==1) && (PC==3) || (MY==2) && (PC==1) || (MY==3) && (PC==2))
		System.out.println("MY 승리 | PC 패배");
	else {
		System.out.println("MY 패배 | PC 승리");
	}
`