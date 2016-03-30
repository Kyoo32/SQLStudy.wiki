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
