※前提条件<br>
以下の項目を事前に確認すること<br>
・VPCのサブネットID<br>
・ELBに割り当てるセキュリティグループ<br>
・ELBに割り当てるEC2インスタンスID<br><br><br>

①ELBの新規作成<br>
```
aws elb create-load-balancer --load-balancer-name <ELB名> --listeners Protocol=HTTP,LoadBalancerPort=80,InstanceProtocol=HTTP,InstancePort=80 --subnets <サブネットID> --scheme internal --security-groups <セキュリティグループID>
```


<br><br>


②ELBのヘルスチェックの設定<br>
```
aws elb configure-health-check --load-balancer-name <設定するELB名> --health-check Target=HTTP:80/png,Interval=30,UnhealthyThreshold=2,HealthyThreshold=2,Timeout=3
```

<br><br>

②ELBのインスタンス割り当て<br>
```
※通常はロードバランシングするので2つのインスタンスを登録する
aws elb register-instances-with-load-balancer --load-balancer-name <対象のELB名> --instances <登録するインスタンスID>
```

