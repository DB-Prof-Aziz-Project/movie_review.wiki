## Mysql-Nodejs 연동 시 `ER_NOT_SUPPORTED_AUTH_MODE` 에러 해결

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
`ALTER USER '[MYSQL 아이디]'@'[MYSQL 주소]' IDENTIFIED WITH mysql_native_password BY '[MYSQL 비밀번호]';`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
ex) `ALTER USER ‘root@‘localhost’ IDENTIFIED WITH mysql_native_password BY ‘tkddms4199’;`

## Mysql-Nodejs 연동 시 `PROTOCOL_ENQUEUE_AFTER_QUIT` 에러 해결

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
`db.end()` 부분 지우거나 호출되지 않게 하기

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
select 해서 가져온 데이터를 쓰고 있는데 데이터베이스와의 연결이 종료되버려서 생기는 에러

## 유용한 명령어
* mysql 서버 접속하기

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
`mysql -uroot -p`

* 모든 유저 보기

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
`select USER();`

* 모든 디비 보기

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
`show databases;`

* 디비 접속하기

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
`use [디비이름];`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
ex) `use my_movie;`

* 모든 테이블보기

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
`show tables;`

## 예상치 못한 포트 종료로 이미 열려있는 포트라고 할 때 해결방법 (localhost 종료하기)
1. 찾기

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
`lsof -i :포트번호`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
ex) `lsof -i :3000`

2. 죽이기

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
`kill -9 [PID]`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
ex) `kill -9 12345`

