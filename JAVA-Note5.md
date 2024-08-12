# 객체지향프로그래밍 기초 Day5
## JAVA


### 1. 상속 복습
학교 앱 : [SchoolApp](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/SchoolApp.java)
[교수](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/Teacher.java)
[직원](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/Staff.java)
[학생](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/Student.java)
[사람](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/Person.java)




### 2. 추상 클래스
예제 : [동물](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/AnimalTest.java)

```
상위 클래스는 하위 클래스에 대한 목차 등 대략적인 내용 작성
하위 클래스로 갈수록 구체적으로 완성
```

* 추상 클래스 선언
> 클래스 선언에 abstract 키워드를 붙임

> 한 개 이상의 추상 메소드를 가지고 있으면 추상 클래스임

> 일반 메소드도 가질 수 있음

> 상속 관계가 필수임 (자식에서 extends 키워드)


* 생성
```
new 연산자를 이용해 객체를 직접 만들지 못함
--> 상속을 통해 자식 클래스만 생성 가능 (목차만 생성)

ex) Animal animal = new Animal(); --> X (오류)
    Animal animal = new Dog(); --> O (자식 클래스만)   
```

* 강제적인 메소드 오버라이딩
> 오버라이딩 안하면 오류남


* 일반 메소드 선언과 차이점
> abstract 키워드 --> abstract 리턴타입 메소드명();

> 메소드 실행 내용인 중괄호{ } 가  없음




### 3. 인터페이스
예제 : [동물](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/AnimalTest.java)

[프린트 인터페이스](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/Printable.java)
[프린트](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/PrintText.java)

[게임 무기](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/Main.java)

* 추상 클래스 보다 더 강제적인 클래스

> 정상적인 클래스, 메소드가 없음
```
추상 메소드, 상수만 가질 수 있음
```

* 메소드의 접근제한자는 public으로 되어야 함


* 확장성이 뛰어남
```
다중 상속을 허용함
ex) public class DrawableRectangle extends Rectangle implements Drawable { }
```

* 다형성

예제 : [차량](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/DriverTest.java)

[dao](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/DaoExample.java)

```
매개변수 타입을 인터페이스로 선언하면 메소드 호출 시 다양한 구현 객체를 대입할 수 있음
```

* 인터페이스 구현
> 인터페이스를 구현하는 클래스에는 implements 키워드를 사용함 (상속은 extends)

* abstract 키워드 생략 가능
> body만 있으면 됨

* 인터페이스 명
```
> 첫 글자는 대문자
> 뒤에는 접미사 (~able)로 사용하는 것이 관례임
```

* 객체 생성 방법
```
무기 무기1 = new 활(); // 방식1 (부모 타입에서 상속 생성)

활 무기1 = new 활(); // 방식2 (자식 타입으로 생성)
```



### 4. 중첩 클래스
예제 : [중첩 인터페이스 버튼](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/ButtonEx.java)

* 클래스 안에 클래스
> ex) A클래스 안에 B클래스가 있으면 A 객체를 생성해야만 B 객체를 생성할 수 있음

* 클래스 안에 정적클래스
> ex) A클래스 안에 static B클래스가 있으면 A객체를 생성하지 않아도 B객체를 생성할 수 있음


* 인터페이스는 내부 클래스(Inner Class)로 많이 사용됨
예제 : [OK 버튼](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/SwingTest.java)


> 내부 (많이 사용됨)

> 익명

> 외부 (사용 거의 안함)




### 5. 이벤트 처리
예제 : 
[Action Event](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day05/ActionEx.java)
* 이벤트 리스너
> 발생한 이벤트를 처리하는 함수





***


### TIP
* 개행을 할 때는 println문을 하나 추가하는게 나음
> 가독성 측면에서도 좋고, 속도도 조금 더 빠름

```
방식 1
System.out.println(p.personInfo() + "\n"); 
			

방식 2 (추천)
p.printAll(); 
System.out.println();
```


* 인터페이스 메소드 오버라이딩
> 인터페이스를 구현할 클래스에서 Ctrl + SpaceBar를 하면 자동으로 오버라이딩할 메소드가 나옴
```
 Ctrl + SpaceBar
```

```
인터페이스를 구현하는 클래스에서 추상 메소드가 없으면 클래스 명에 오류가 뜨는데
그 오류를 클릭하면 메소드 오버라이딩이 안된 것들 모두 오버라이딩할 수 있음
```

* 데이터 접근 객체
> dao --> DataAccessObject

* 자동으로 호출되는 함수 = 콜백함수

* 참조 변수, 익명
> 따로 시켜야 할 일이 없을 때 굳이 참조 변수가 없어도 됨 --> 익명 사용

> 참조 변수를 받고 일을 시켜야 할 때 --> 참조 변수 사용