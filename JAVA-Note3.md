# 객체지향프로그래밍 기초 Day3
## JAVA


### 1. 배열
예제 : [Ex1](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/RefType.java)

* 배열 선언 방식
> 자료형[] 변수; (이게 일반적)

> 자료형 변수[];

* 배열의 요소는 Iterable한 값이 들어감

* 배열의 각 요소별 위치는 인덱스로 구분되기 때문에 첫 시작의 위치는 인덱스 0번째임

* 배열과 for문은 대부분 같이 사용됨 (Iterable한 값이기 때문)
> for문의 조건식에서 배열의 길이만큼 사용하려면 배열의 변수.length를 하면 됨

* 모든 참조형 변수들의 기본 값은 null로 초기화 해줘야 함



### 2. 다차원 배열
예제 : 

* 다차원 배열 선언 방식

> 1차원 배열과 비슷하지만 대괄호가 추가됨 => ex) int[][] multArr = new int[행][열];

> 선언과 동시에 초기화도 가능 => ex) int[][] multArr = null;

* 2차원 배열의 열은 대괄호로 구분됨 => ex) int[][] multArr = { {10,20}, {30,40} }; 



### 3. 향상된 for문 (for each문)
* for (자료형 변수 : 배열) { 실행문; }
> 컬렉션이나 배열에서 기본 for문 보다 간단하게 사용할 수 있음


### 4. 열거 타입 (Enum)
* 열거 타입 이름의 첫 글자는 대문자로 하고 camel 스타일로 하는게 관례임

* 열거 타입의 값은 상수로 모두 대문자로 쓰는 것이 관례임


### 5. 객체

* Calendar 객체
> 싱글톤 패턴으로 new 키워드로 새로 생성하지 못함 => 사용만 가능

> ex) Calendar cal = Calendar.getInstance();

> Calendar는 상수로 접근 가능한 표현이 많음

> ex) cal.get(Calendar.DAY_OF_WEEK) --> 오늘이 무슨 요일인 지 숫자로 알려줌 (1~7 : 일~토)


### 6. 객체 지향 프로그래밍 OOP (중요)
* 객체들을 먼저 만들고, 이 객체들을 하나씩 조립해 상호작용 시켜 완성된 프로그램을 만드는 것

* 객체 모델링 (클래스 선언) : 현실 세계의 사물을 자바의 속성(필드)과 동작(메소드)으로 구분 시키는 것

> 객체 모델링의 구성을 (클래스 멤버)라고 함

> 생성자 : new 연산자로 객체를 생성할 때 객체의 초기화 역할 (선언 형태는 메소드와 비슷하지만 생성자는 반환 타입이 없음)

*  클래스 명 : 설계도 이름

> 클래스로부터 객체를 생성하려면 객체 생성 연산자인 new가 필요
```
참조 변수 = 클래스
``` 

* 객체 모델링 과정
> 추상화(abstract) 개념으로 핵심 내용만 추출함

* 객체 모델링 구성
```
 * 속성 (필드) : 변수 선언 (멤버 변수)
> has - a 관계가 어색하지 않아야 함
ex) 사람은 이름을 가진다.
String name;
int age;


* 생성자
> 객체 모델링을 진행하는 클래스 명과 같은 이름
ex) 기본 생성자 => public Person() { }


* 메소드 (동작)
ex) void smile() {
		System.out.println("웃는다.");
	}
	
	void eat() {
		System.out.println("먹는다.");
	}
```

* 실제 사용은 다른 클래스에서 호출하여 속성 값을 동적으로 할당하여 사용할 수 있음

* 







***

### TIP
* 배열 내 MAX값 찾기
> max 값을 받아낼 변수에 먼저 배열의 임의의 인덱스를 대입 시켜줌 ex) max = score[0];

> 그 다음 for문과 if문을 활용해 가장 큰 값을 찾아줌### 
```
max = score[0]; // 가상의 값 최고 점수로 설정
				for(int i=0; i < score.length; i++) {
					if(score[i] > max) {
						max = score[i];
					}
```


***

### 프로그래머스 예제
* 입력받은 str을 입력받은 n 만큼 반복

```
import java.util.Scanner;

public class PM_Ex {

	public static void main(String[] args) {
		
		Scanner sc = new Scanner(System.in);
		String str = sc.next();
		int n = sc.nextInt();
		
		for(int i=0; i < n; i++)
			System.out.print(str + " ");
		
	}

}
```