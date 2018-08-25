■前提環境
・CentOS7
<br>
※1 ORACLE DB 12cがインストールされていること<br>
※2 ORACLEユーザで作業すること
<br><br><br><br>

①netcaサイレント実行<br>
```
netca -silent -responsefile /home/oracle/response/netca.rsp
```
※作成されるリスナー名：LISTENER、ポート：1521
<br><br><br><br>
DBCAにてサイレントでCREATE DATABASE実行
```
su - oracle
dbca -silent -createdatabase -responsefile /home/oracle/response/dbca.rsp
```
