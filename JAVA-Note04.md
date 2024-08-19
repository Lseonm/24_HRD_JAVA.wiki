# 객체지향프로그래밍 기초 Day4
## JAVA


### 1. 클래스 복습
예제 : [클래스](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/Main.java)

[인력](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/Person.java)
[구인구직 어플](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/JobApp.java)

* 클래스 멤버 구성
```
* 필드(속성)
> 객체 외 데이터를 저장하는 역할 (멤버 변수)


* 생성자 
> 기본 생성자(직접 안 만들어도 컴파일러가 자동으로 만들어줌)

> 인자 생성자(매개변수) => 인자 생성자를 만들려면 기본 생성자도 같이 만들어야 함.


* 메소드
> 동작(행위)
```

* ArrayList<>
> 클래스만 담을 수 있음

> <> int형 같이 기본 타입은 담지 못함 -> Integer같은 함수 사용


* public이 있는 같은 클래스에서 또 다른 클래스를 만들 때는 public을 다시 사용하면 안됨
```
ex) public class Main { }
    
    class House { }
```

* 정적 메소드 (static)
```
> 정적 메소드는 객체로 접근하는게 아니라 해당 클래스로 접근해야 함 (중요)
```

### 2. fianl 필드와 상수
* 상수는 static fianl, 대문자 변수로 만들 수 있음
> 상수 사용 시 두 단어의 혼합은 _를 이용함 => ex) MAX_BALANCE


### 3. 패키지
* 패키지 선언
> package 상위패키지.하위패키지;

* 다른 패키지의 클래스 사용
> import문을 사용


### 4. 접근 제한자
```
public : 공개
protected : 같은 패키지, 자식 객체
default : 같은 패키지만
private : 완전 은닉 (외부 접근 금지(내부만))
```


### 5. 캡슐화 (정보 은닉) 
예제 : [계좌](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/Account1.java)
[은행어플](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/BankApplication.java)

*  다른 클래스에서 현재 클래스의 중요한 데이터(멤버 변수)의 값을 마음대로 바꾸지 못하게 함

*  접근제한자 private로 정보 은닉

*  허용 방법
> 내가 설정한 메소드로를 이용해서만 변경 가능 (getter, setter 메소드) 


> getter, setter는 무조건 public으로 해놔야 함


* 접근자(변경자)메소드
예제 : [getter,setter](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/GetterSetter.java)

> getter : 정보은닉 필드 값 확인

> setter : 정보은닉 필드 값 설정 


* setter는 매개변수 O, 반환 X

* getter는 매개변수 X, 반환 O

```
ex) public void setName(String name) {
		this.name = name;
	}
	
	public String getName() {
		return name;
	}
```



* 함수 자동완성 (이클립스)
```
Source -> Generate Getters and Setters
```



### 6. 상속
예제 : [Phone](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/Phone.java)
[SmartPhone](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/SmartPhone.java)
[main](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/SmartPhoneExample.java)

* 자식 클래스에 extends 키워드 사용


* 다중 상속 허용 X 
> 부모클래스 하나만 허용


* is-a 관계
> ex) 스마트폰은 폰이다.


* 상속 관계에서 자식 생성자에서 부모 생성자를 호출하는 방법
> super 키워드 사용

> super 키워드는 무조건 자식 생성자의 첫 줄에 나와야 함

> 부모, 자식 모두 기본 생성자 일 경우 생략해도 자동으로 사용됨



* 메소드 오버라이딩
예제 : [타이어](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/Tire.java)
[타이어 자식](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/KumhoTire.java)
[타이어 자식](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/HankookTire.java)
[main](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/GetterSetter.java)


> 부모 --> 자식 메소드를 물려받은 걸 고쳐쓰는 것

```
부모 메소드의 선언부(리턴 타입, 메소드 이름, 매개변수)와 동일해야 함 (함수만 재구성)
```


### 7. final 
* fianl 클래스
> 상속 불가 (자식(하위) 클래스 만들 수 없음)

* final 메소드
> 메소드 오버라이딩 할 수 없음

* final 변수
> 상수 만드는 방법



### 8. 다형성
예제 : [게임](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day04/GameTest.java)

* 다형성
> 메소드 오버라이딩


> 메소드 오버로드

* 다형성 형성 조건
> 상속









***


### TIP
* import static java.lang.System.out;
```
out.println(" "); 만 써도 출력문 출력됨
```

* 디지털 문해력 키우기 (생각한 대로 코드 작성 및 코드 읽기)

* 객체 생성 방법
```
	Account1 newAccount = new Account1(ano, owner, balance);

	accountArray.add(newAccount);

```

* 이클립스에서 한글 상태, 영문 상태별 단축키
```
영문 상태일 경우 주석 단축키 사용 안됨
```

* 이클립스 메뉴 사용
```
> 메뉴 Source 에 미리 정의된 메소드 형태 사용 가능
```