■前提環境
・CentOS7
<br>
※1 ORACLE DB 12cがインストールされていること<br>
※2 ORACLEユーザで作業すること
<br><br><br><br>

①Oracle リスナーの作成<br>
netcaサイレント実行<br>
```
oracle:# netca -silent -responsefile /home/oracle/response/netca.rsp
```
※作成されるリスナー名：LISTENER、ポート：1521
<br><br><br><br>
②CREATE DATABASE実行<br>
1.1.レスポンスファイル修正<br>
```
oracle:# vi dbca.rsp

※主な修正箇所（例：）
・グローバルDB名
gdbName=genddb
・SID
sid=orcl
・テンプレート名
templateName=New_Database.dbt
・sysユーザのpassword
sysPassword=
・systemユーザのpassword
systemPassword=
・EMの設定（構成する場合）
emConfiguration=DBEXPRESS
・データファイル作成の場所
datafileDestination=/DATA
・キャラクタセットの設定
characterSet=JA16EUCTILDE
```

1.2.DBCAにてサイレント実行<br>
```
oracle:# dbca -silent -createdatabase -responsefile /home/oracle/response/dbca.rsp
```
<br><br><br><br>
③sqlplusにてsysdba権限でローカル接続<br>
```
oracle:# sqlplus / as sysdba
```
