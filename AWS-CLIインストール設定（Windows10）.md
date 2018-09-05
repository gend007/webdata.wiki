①AWS CLI MSIダウンロード<br>
```
https://s3.amazonaws.com/aws-cli/AWSCLI64PY3.msi
```
表示される手順に従いインストール（基本画面のまま進めるだけ）<br><br>

②インストール確認<br>
以下のコマンドを実行し、AWS CLIが正常にインストールされたか確認<br>
```
$ aws --version
```

><pre>aws-cli/1.11.84 Python/3.6.2 Windows/7 botocore/1.5.47</pre>

<br><br>
③AWSマネージメントコンソールから認証情報取得<br><br>
以下のリンク参考に認証情報をPCのローカルへ保存する<br>
```
http://docs.aws.amazon.com/general/latest/gr/getting-aws-sec-creds.html
```

<br><br>

④AWS CLI の設定<br>
以下のコマンドを実行する<br>
```
$ aws configure
AWS Access Key ID [None]:  ←③手順で取得した認証情報のAccess Key IDを入力
AWS Secret Access Key [None]: 　←③手順で取得した認証情報のSecret Access Keyを入力
Default region name [None]: ap-northeast-1　←リージョンは東京
Default output format [None]: json　←json,text,tableが選択できる
```

<br>
⑥認証情報が正しく設定されていること、および AWS に接続できることを確認<br>

```
$ aws ec2 describe-regions --output table
```

```
----------------------------------------------------------
|                     DescribeRegions                    |
+--------------------------------------------------------+
||                        Regions                       ||
|+-----------------------------------+------------------+|
||             Endpoint              |   RegionName     ||
|+-----------------------------------+------------------+|
||  ec2.ap-south-1.amazonaws.com     |  ap-south-1      ||
||  ec2.eu-west-3.amazonaws.com      |  eu-west-3       ||
||  ec2.eu-west-2.amazonaws.com      |  eu-west-2       ||
||  ec2.eu-west-1.amazonaws.com      |  eu-west-1       ||
||  ec2.ap-northeast-3.amazonaws.com |  ap-northeast-3  ||
||  ec2.ap-northeast-2.amazonaws.com |  ap-northeast-2  ||
||  ec2.ap-northeast-1.amazonaws.com |  ap-northeast-1  ||
||  ec2.sa-east-1.amazonaws.com      |  sa-east-1       ||
||  ec2.ca-central-1.amazonaws.com   |  ca-central-1    ||
||  ec2.ap-southeast-1.amazonaws.com |  ap-southeast-1  ||
||  ec2.ap-southeast-2.amazonaws.com |  ap-southeast-2  ||
||  ec2.eu-central-1.amazonaws.com   |  eu-central-1    ||
||  ec2.us-east-1.amazonaws.com      |  us-east-1       ||
||  ec2.us-east-2.amazonaws.com      |  us-east-2       ||
||  ec2.us-west-1.amazonaws.com      |  us-west-1       ||
||  ec2.us-west-2.amazonaws.com      |  us-west-2       ||
|+-----------------------------------+------------------+|
```
