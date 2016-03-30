##### 먼저, 웬만하면 까먹지 마세요 ㅠㅠ <br />아래 방법은 데이터 백업이 되어 있다는 전제가 있습니다. <br />그러므로, 평소에 데이터 백업을 해놉시다!

#### 1. local mac에서 mysql 삭제
- sudo rm /usr/local/mysql(디렉토리 위치 다를 수 있음)
- sudo rm -rf /usr/local/mysql*
- sudo rm -rf /Library/StartupItems/MySQLCOM
- sudo rm -rf /Library/PreferencePanes/My*
- rm -rf ~/Library/PreferencePanes/My*
- sudo rm -rf /Library/Receipts/mysql*
- sudo rm -rf /Library/Receipts/MySQL*
- sudo rm -rf /var/db/receipts/com.mysql.*
- sudo vi /etc/hostconfig -> //MYSQLCOM =_YES_
- [출처](http://blog.acronym.co.kr/530) 

#### 2. mysql 다시 설치하고 root@localhost password 변경
- [참고블로그](http://uiandwe.tistory.com/1034)의 1,2,3,6사항 따라하기.
- mysql5.7 이후 버전은 참고블로그의 7번사항 대신 아래와 같은 명령어를 사용한다.
     - ALTER USER 'root'@'localhost'IDENTIFIED BY 'new_password' PASSWORD EXPIRE; 
     - [mysql reference](https://dev.mysql.com/doc/refman/5.7/en/alter-user.html)

#### if socketError happens like below
```
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/tmp/mysql.sock' (38)
```
* 방법1. 데몬 실행되는지 확인하고, 없다면 데몬실행시킨다.
    - sudo /usr/local/mysql/bin/mysqld_safe &
    - [stackOverflow 참고 질문](http://serverfault.com/questions/459316/error-2002-mysql-socket-tmp-mysql-sock)
* 방법2. mysql server start 실행 후 다시 해보기
    - sudo /usr/local/mysql/support-files/mysql.server start 



