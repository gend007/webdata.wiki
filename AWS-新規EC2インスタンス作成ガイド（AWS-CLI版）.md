■前提条件<br>
AWS CLIのセットアップが完了していること<br><br><br>

①新規インスタンス用のセキュリティグループ作成<br>
```
aws ec2 create-security-group --group-name <セキュリティグループ名> --vpc-id <VPC ID> --description <"説明">
```

<br><br><br>


②セキュリティグループへ着信トラフィックを許可するルール追加<br>
```
$ aws ec2 authorize-security-group-ingress --group-id <グループID> --protocol tcp --port <ポート番号> --cidr <IPアドレス>
```
※参考<br>
EC2-classicの場合は下記のコマンドを使用する<br>
```
$ aws ec2 authorize-security-group-ingress --group-name <グループ名> --protocol tcp --port <ポート番号> --cidr <IPアドレス>
```

<br><br><br>

③新規インスタンス用キーペアを作成<br>
```
$ aws ec2 create-key-pair --key-name <キーペア名> --query "KeyMaterial" --output text > <キーペア保存先パス>
```

<br><br><br>

④EC2インスタンス作成
```
$ aws ec2 run-instances --image-id <イメージID> --security-group-ids <セキュリティグループID> --count 1 --instance-type <インスタンスタイプ> --key-name <キーペア名> --query "Instances[0].InstanceId"
```


<br><br><br>

⑤インスタンスのブリック IP アドレスを取得<br>
```
$ aws ec2 describe-instances --instance-ids <インスタンスID> --query "Reservations[0].Instances[0].PublicIpAddress"
```

<br><br><br>

⑥SShにてインスタンスへ接続確認

