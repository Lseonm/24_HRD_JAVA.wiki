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

> Connection 인터페이스 : Statement, PreparedStatement, CallableStatement 구현 객체 생성 및 트랜잭션 처리 및 DB 연결 끊을 때 사용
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


* 명령어는 대.소문자 구분 없이 사용가능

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
```

> ALTER

> DROP

> TRUNCATE (DML 성질) : 틀만 남겨두고 모든 데이터 삭제

* 자료형
> VARCHAR -> 자바의 String으로 생각
```
자바에서는 " " 큰 따옴표로 구분했지만
DB에서는 ' ' 작은 따옴표로 구분함
```

* DML
> SELECT

> INSERT INTO ( ) ~ VALUES( )

> DELETE FROM ~ WHERE (DDL의 DROP, TRUNCATE와 다르게 ROLLBACK 가능)

> UPDATE ~ SET









### TIP
