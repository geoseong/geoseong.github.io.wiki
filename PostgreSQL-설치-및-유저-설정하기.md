## EDB를 통한 설치 및 삭제
PostgreSQL을 [EDB 페이지](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)를 통해 Installer를 다운받고 설치를 했었다.

설치 후 postgre(psql) command도 유효하지 않았고,
/Library/PostgreSQL/12/bin 경로에 있길래 거기에 직접 들어가서 접속 시도를 해 보았다.

그런데 로그인을 하려는데 자꾸 비밀번호가 안 맞는지 접속이 안 되었다..
내가 패키지로 설치할 때 설정한 비밀번호로 분명 입력했는데...

```sh
/Library/PostgreSQL/12/bin$ ./psql -U postgre
Password for user postgre: 
psql: error: could not connect to server: FATAL:  password authentication failed for user "postgre"
```

그래서 지우기로 했다.

[stackoverflow.com: PosgreSQL 완벽히 지우는 방법](https://stackoverflow.com/a/51611627/8026431)

## brew를 통한 설치 및 세팅
### 설치
```
$ brew install postgresql
```
### 서비스 시작
```
$ brew services start postgresql
```
### 사용자 생성
```
$ createuser -P -s <userId>
```
### psql 접속 및 데이터베이스 생성
```
$ psql postgres
postgres=# CREATE DATABASE <databaseName>;
```