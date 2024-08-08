# 객체지향프로그래밍 기초 Day3
## JAVA

### 1. 배열
예제 : [Ex1](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day02/RefType.java)

* 배열 선언 방식
> 자료형[] 변수; (이게 일반적)

> 자료형 변수[];

* 배열과 for문은 대부분 같이 사용됨
> for문의 조건식에서 배열의 길이만큼 사용하려면 배열의 변수.length를 하면 됨







***

### 프로그래머스 예제
* 입력받은 str을 입력받은 n 만큼 반복

`import java.util.Scanner;

public class PM_Ex {

	public static void main(String[] args) {
		
		Scanner sc = new Scanner(System.in);
		String str = sc.next();
		int n = sc.nextInt();
		
		for(int i=0; i < n; i++)
			System.out.print(str + " ");
		
	}

}`


***

### TIP
* 