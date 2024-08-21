### shortcut key
* 새로 만들기 : Ctrl + n 

* 출력문 : sysout + (Ctrl + SpaceBar) + Enter

* 실행 : Ctrl + F11

* 해당 줄 위치 이동 : Alt + 방향키

*  Rename : Alt + Shift + R

* 코드 정렬 : 원하는 부분 드래그 후 Ctrl + Shift + F


***


### USE TIP
* import static java.lang.System.out;
```
out.println(" "); 만 써도 출력문 출력됨
```

* 이클립스 메뉴 사용
> 메뉴 -> Source
```
미리 정의된 메소드 형태 사용
```
```
getter,setter 메소드 생성
```

* 주석 단축키 사용 안될 때
```
하단바에 [한] 아이콘에서 한국어 (Microsoft 입력기) 클릭
```

* 구문 자동 완성 기능
```
~~ + (Ctrl + SpaceBar) + Enter
```
```
ex) try ~ catch 문 등 자동 완성 기능 : try + (Ctrl + SpaceBar) + Enter
ex) 출력문 : sysout + (Ctrl + SpaceBar) + Enter
```

* 인터페이스 메소드 오버라이딩
```
인터페이스를 구현하는 클래스에서 추상 메소드가 없으면 클래스명에 오류가 뜨는데
그 오류를 클릭하면 메소드 오버라이딩이 안된 것들 모두 오버라이딩할 수 있음
```
```
인터페이스를 구현할 클래스에서 Ctrl + SpaceBar를 하면 자동으로 오버라이딩할 메소드가 나옴
```

* 파일 경로를 넣을 때는 역슬래시를 2번 \\ 이나 슬래스 1번 / 을 써줘야 함
```
ex) FileReader fr = new FileReader("src\\day07\\FileOut.java");

ex) File file = new File("C:/Temp/file.txt");
```