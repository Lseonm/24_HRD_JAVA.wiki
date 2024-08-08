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


### 6. 객체 지향 프로그래밍 (중요)
* 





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