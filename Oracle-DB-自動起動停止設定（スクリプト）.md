■前提環境
・Cent OS7

①oratabファイルを編集<br>

```
###スクリプトによる自動起動の有効化
root:# vi /etc/oratab

orcl:/u01/app/oracle/product/12.2.0/db_1:Y　←NをYに修正
```
<br><br><br><br>
②起動停止スクリプト配置<br>

```

###スクリプトは以下に配置
/etc/init.d
```
