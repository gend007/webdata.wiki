■前提環境
・CentOS7
<br><br><br><br>
※①～⑤まではrootユーザで実行すること
<br><br><br><br>
①Oracle DB 12cインストール前提のリポジトリインストール<br>
<pre>
yum -y install binutils compat-libcap1 gcc gcc-c++ glibc glibc.i686 glibc-devel glibc-devel.i686 ksh libaio libaio.i686 libaio-devel libaio-devel.i686 libgcc libgcc.i686 libstdc++ libstdc++.i686 libstdc++-devel libstdc++-devel.i686 compat-libstdc++-33 compat-libstdc++-33.i686 libXi libXi.i686 libXtst libXtst.i686 make sysstat e2fsprogs e2fsprogs-libs libX11 libX11.i686 libXau libXau.i686 libxcb libxcb.i686 net-tools nfs-utils smartmontools
</pre>
<br><br><br><br>
②カーネルパラメータ設定
<pre>
MEMTOTAL=$(free -b | sed -n '2p' | awk '{print $2}')
SHMMAX=$(expr $MEMTOTAL / 2)
SHMMNI=4096
PAGESIZE=$(getconf PAGE_SIZE)

cat >> /etc/sysctl.conf << EOF
fs.aio-max-nr = 1048576
kernel.shmmax = $SHMMAX
kernel.shmall = $(expr \( $SHMMAX / $PAGESIZE \) \* \( $SHMMNI / 16 \))
kernel.shmmni = $SHMMNI
kernel.sem = 250 32000 100 128
net.ipv4.ip_local_port_range = 9000 65500
net.core.rmem_default = 262144
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048576
EOF

sysctl -p
</pre>
<br><br><br><br>
③Oracle DB用のグループおよびユーザ作成
<pre>
groupadd -g 54321 oinstall
groupadd -g 54322 dba
groupadd -g 54323 oper
groupadd -g 54324 backupdba
groupadd -g 54325 dgdba
groupadd -g 54326 kmdba
groupadd -g 54327 racdba

useradd -u 1200 -g oinstall -G dba,oper,backupdba,dgdba,kmdba,racdba -d /home/oracle oracle
</pre>
<br><br><br><br>
④インストール先のディレクトリ作成
<pre>
mkdir -p /u01/app/oracle
chown oracle:oinstall /u01/app/oracle
mkdir -p /u01/app/oraInventory
chown oracle:oinstall /u01/app/oraInventory
chmod -R g+w /u01
</pre>
<br><br><br><br>
⑤Oracleユーザのリソース設定
<pre>
vi /etc/pam.d/login
session    required     pam_limits.so

vi /etc/security/limits.conf
oracle  soft  nproc   2047
oracle  hard  nproc   16384
oracle  soft  nofile  1024
oracle  hard  nofile  65536
oracle  soft  stack   10240
oracle  hard  stack   32768
</pre>
<br><br><br><br>
※ここからはoracleユーザで実行<br>
⑥oracleユーザへスイッチし、環境変数設定
<pre>
su - oracle
vi ~/.bash_profile
umask 022
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=${ORACLE_BASE}/product/12.2.0/db_1
export PATH=$ORACLE_HOME/bin:$PATH:$HOME/bin
export LD_LIBRARY_PATH=$ORACLE_HOME/lib
export ORACLE_SID=orcl
export NLS_LANG=Japanese_japan.ja16euctilde
export LC_ALL=ja_JP.utf8

PATH=$PATH:$HOME/.local/bin:$HOME/bin:$ORACLE_HOME/bin


export PATH

. ~/.bash_profile
</pre>
<br><br><br><br>
⑦Oracle DB 12cをサイレントインストール
<pre>
./runInstaller -ignoreSysPrereqs -waitforcompletion -silent -responseFile /home/oracle/response/db_install.rsp

以下のメッセージが表示されるが、問題なし
[WARNING] [INS-13014] ターゲット環境は、いくつかのオプションの要件を満たしていません。
原因: 一部のオプションの前提条件が満たされていません。詳細はログを参照してください。installActions2018-08-22_10-54-16PM.log
情報: アクション: ログから失敗した前提条件チェックのリストを確認します: installActions2018-08-22_10-54-16PM.log。次に、ログ・ファイルまたはインストレーション・マニュ
アルのいずれかから、前提条件を満たす適切な構成を見つけ、手動で修正してください。
</pre>
<br><br><br><br>
⑧rootユーザにてスクリプトを実行する
<pre>
exit
/u01/app/oraInventory/orainstRoot.sh
/u01/app/oracle/product/12.2.0/db_1/root.sh
</pre>
<br><br><br><br>
⑨DBCAにてサイレントでCREATE DATABASE実行
<pre>
su - oracle
dbca -silent -createdatabase -responsefile /home/oracle/response/dbca.rsp
</pre>
