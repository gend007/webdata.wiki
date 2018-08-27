①AWS CLI MSIダウンロード<br>
```
https://s3.amazonaws.com/aws-cli/AWSCLI64PY3.msi
```
表示される手順に従いインストール（基本画面のまま進めるだけ）<br><br>

②インストール確認<br>
以下のコマンドを実行し、AWS CLIが正常にインストールさせたか確認<br>
```
aws --version
aws-cli/1.11.84 Python/3.6.2 Windows/7 botocore/1.5.47
```

③AWSマネージメントコンソールから認証情報取得<br><br>
以下のリンク参考に認証情報をPCのローカルへ保存する<br>
```
http://docs.aws.amazon.com/general/latest/gr/getting-aws-sec-creds.html
```
