# 객체지향프로그래밍 기초 Day2
## JAVA

### 1-1. 조건문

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


### 1-2. 반복문

* for 반복문
> for(초기값; 조건식; 증감식)으로 구성 => ex) for(int i=0; i<10; i++) { }


* while 문
> for문과 달리 while(조건식)이 들어오기 전에 초기값이 선언되어야 함

* do ~ while 문
> 무조건 한 번 실행한 후 while(조건식)이 실행됨 (마찬가지로 초기값이 먼저 선언되어야 함)


### 2. Random 함수
* 임의의 수를 생성하고 수를 다루는 내장 객체
> 객체 생성은 참조형 변수 생성 방식과 같음 => new 키워드

> ex) Random rand = new Random();

* nextint() 안의 매개변수에 들어갈 수는 인덱스 값 0부터 들어감
> ex) rand.nextInt(4) => 0~3 까지, rand.nextInt(45) + 1 => 1 ~ 45 까지 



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