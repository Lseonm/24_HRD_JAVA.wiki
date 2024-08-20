# 객체지향프로그래밍 기초 Day9
## JAVA


### 1. 자바 데이터베이스
* JDBC
> Java DataBase Connection

* JDBC는 DBMS 종류와 상관없이 동일하게 사용 가능한 클래스와 인터페이스로 구성됨

* JDBC Driver (각 DB벤더에 맞는 드라이버 사용)
> JDBC 인터페이스 구성
```
> DriverManager 클래스 : JDBC Driver 관리 및 DB와 연결해 Connection 구현 객체 생성

> Connection 인터페이스 : Statement, PreparedStatement, CallableStatement 구현 객체 생성 및 
  트랜잭션 처리 및 DB 연결 끊을 때 사용
```
```
> Statement 인터페이스 : SQL의 DDL, DML 실행 시 사용

> PreparedStatement : SQL의 DDL, DML 문 실행 시 사용. (매개변수화된 SQL문을 써 편리성과 보안성 유리)
(Statement보다 향상됨)

> CallableStatement : DB에 저장된 프로시저와 함수를 호출
```
```
> ResultSet : DB에서 가져온 데이터를 읽음
```


* Oracle 설치
> Eneterprise Edition : https://www.oracle.com/database/technologies/oracle-database-software-downloads.html#19c

* MySQL 설치 (mysql 설치함)
> Windows (x86, 64-bit), MSI Installer : https://dev.mysql.com/downloads/mysql/


### 2. 데이터베이스 명령어
```
명령어는 대.소문자 구분 없이 사용가능
```
* DDL
> DB 및 TABLE 생성 (CREATE)
```
ex) CREATE DATABASE DBExam;

USE DBExam;

CREATE TABLE person (
name VARCHAR(20),
phone VARCHAR(20),
email VARCHAR(20),
PRIMARY KEY(phone));

* 자료형
> VARCHAR -> 자바의 String으로 생각
```

> ALTER

> DROP

> TRUNCATE (DML 성질) : 틀만 남겨두고 모든 데이터 삭제


```
자바에서는 " " 큰 따옴표로 구분했지만
DB에서는 ' ' 작은 따옴표로 구분함
```

* DML
> SELECT

> INSERT INTO ( ) ~ VALUES( )

> DELETE FROM ~ WHERE (DDL의 DROP, TRUNCATE와 다르게 ROLLBACK 가능)

> UPDATE ~ SET




### 3. DB 연결 방법
```
1. 빌드 패스 (Build Path)
> jar 파일 업로드
Build Path -> configure Build Path -> Libraries -> ClassPath -> Add External JARs



2. JDBC Driver 필요 (DB벤더마다 다름)
ex) Class.forName("com.mysql.cj.jdbc.Driver");  --> MySql 연결

Class.forName("oracle.jdbc.OracleDriver"); --> Oracle 연결



3. 연결 필요 정보
> DBMS가 설치된 컴퓨터의 IP주소 (localhost 사용)
> DBMS가 허용하는 포트 번호
> 사용자(DB계정) 및 비밀번호
> 사용하고자 하는 DB 이름 필요
ex) String url = "jdbc:mysql://localhost:3306/DBExam"; // 드라이버/DB 서버 ip:포트 번호/DB명
    String id = "root"; // DB 아이디
    String pwd = "1234"; // DB 비밀번호
			
    con = DriverManager.getConnection(url, id, pwd); // DriverManager는 getter메소드임



4. SQL문 실행을 위한 Statement, PreparedStatement 객체 생성



5. ResultSet으로 확인
ex) ResultSet row = st.executeQuery(sql); // SQL문 실행 (executeQuery);


```

* Statement, PreparedStatement 차이점
```
* Statement 활용

ex) String sql = "INSERT INTO person VALUES ('이자바', '010-1443-4331', 'Lee@a.com', 19)";
			
	// new 키워드 X -> con 을 통해 접근
	Statement st = con.createStatement();
			
	// 데이터 추가 명령 전송
	int row = st.executeUpdate(sql);




* PreparedStatement 활용 (더 많이 사용됨 -> 추가할 값이 많아서 더 편리함)
> 값과 분리 -> 값을 넣을 때는 setter 메소드 사용 (DB에서 설정한 자료형으로 설정  ex) name속성이 VARCHAR 형이면 setString)
> 실제 값이 들어갈 자리에 ? 가 들어감 (속성만큼 ?를 넣어야 함)

	String sql2 = "INSERT INTO person VALUES (?, ?, ?, ?)";

	PreparedStatement ps = con.prepareStatement(sql2);
			
	ps.setString(1, "장길동"); // DB는 인덱스 1부터 시작 -> 첫 번째 인덱스 자리에 값 넣기
	ps.setString(2, "010-5555-3333"); // 두 번째 인덱스 자리에 값 넣기
	ps.setString(3, "jang@a.com"); // 세 번째 인덱스 자리에 값 넣기
	ps.setInt(4, 21); // 네 번째 인덱스 자리에 값 넣기
			
	int row2 = ps.executeUpdate(); // SQL문 실행
```
 

* DB 실행
> INSERT 
```
객체명.executeUpdate();


지역 변수를 새로 선언해서 해당 객체 명으로 실행함.

ex) int row = ps.executeUpdate(); // SQL문 실행


if(row > 0)
	System.out.println("저장 성공");
else {
	System.out.println("데이터 저장 실패");
}
```

> SELECT
```
객체명.executeQuery();
ex) String sql = "SELECT * From users WHERE userid = ? ";
			
			ps = con.prepareStatement(sql);
			ps.setString(1, "hong");
			
			row = ps.executeQuery();
			
			if(row.next()) {
				System.out.println("데이터 조회 성공");
				String name = row.getString("username");
				int age = row.getInt("userage");
				
				System.out.println("유저 이름 : " + name);
				System.out.println("유저 나이 : " + age);
			}
			else {
				System.out.println("데이터 조회 실패..");
			}


```

예제 : [DB Test](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day09/DBTest.java)

[Board INSERT](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day09/BoardsInsertEx.java)
[Board SELECT](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day09/BoardsSelectEx.java)

[Person](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day09/Person.java)
[Person SELECT](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day09/personSelectEx.java)

[Users](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day09/Users.java)
[Users INSERT](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day09/UsersInsertEx.java)
[Users SELECT](https://github.com/Lseonm/24_HRD_JAVA/blob/main/day09/UsersSelectEx.java)












### TIP
