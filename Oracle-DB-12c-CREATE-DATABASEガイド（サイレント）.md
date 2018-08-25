■前提環境
・CentOS7
<br>
※1 ORACLE DB 12cがインストールされていること<br>
※2 ORACLEユーザで作業すること
<br><br><br><br>

①DBCAにてサイレントでCREATE DATABASE実行
```
su - oracle
dbca -silent -createdatabase -responsefile /home/oracle/response/dbca.rsp
```
