■前提環境
・CentOS7
<br><br><br><br>
※①～⑤まではrootユーザで実行すること
<br><br><br><br>
①Oracle DB 12cインストール前提のリポジトリインストール<br>
yum -y install binutils compat-libcap1 gcc gcc-c++ glibc glibc.i686 glibc-devel glibc-devel.i686 ksh libaio libaio.i686 libaio-devel libaio-devel.i686 libgcc libgcc.i686 libstdc++ libstdc++.i686 libstdc++-devel libstdc++-devel.i686 compat-libstdc++-33 compat-libstdc++-33.i686 libXi libXi.i686 libXtst libXtst.i686 make sysstat e2fsprogs e2fsprogs-libs libX11 libX11.i686 libXau libXau.i686 libxcb libxcb.i686 net-tools nfs-utils smartmontools
<br><br><br><br>
②カーネルパラメータ設定<br>
MEMTOTAL=$(free -b | sed -n '2p' | awk '{print $2}')<br>
SHMMAX=$(expr $MEMTOTAL / 2)<br>
SHMMNI=4096<br>
PAGESIZE=$(getconf PAGE_SIZE)<br>

cat >> /etc/sysctl.conf << EOF<br>
fs.aio-max-nr = 1048576<br>
kernel.shmmax = $SHMMAX<br>
kernel.shmall = $(expr \( $SHMMAX / $PAGESIZE \) \* \( $SHMMNI / 16 \))<br>
kernel.shmmni = $SHMMNI<br>
kernel.sem = 250 32000 100 128<br>
net.ipv4.ip_local_port_range = 9000 65500<br>
net.core.rmem_default = 262144<br>
net.core.rmem_max = 4194304<br>
net.core.wmem_default = 262144<br>
net.core.wmem_max = 1048576<br>
EOF<br>

sysctl -p
<br><br><br><br>
③Oracle DB用のグループおよびユーザ作成<br>
groupadd -g 54321 oinstall<br>
groupadd -g 54322 dba<br>
groupadd -g 54323 oper<br>
groupadd -g 54324 backupdba<br>
groupadd -g 54325 dgdba<br>
groupadd -g 54326 kmdba<br>
groupadd -g 54327 racdba<br>

useradd -u 1200 -g oinstall -G dba,oper,backupdba,dgdba,kmdba,racdba -d /home/oracle oracle
<br><br><br><br>
④インストール先のディレクトリ作成<br>
mkdir -p /u01/app/oracle<br>
chown oracle:oinstall /u01/app/oracle<br>
mkdir -p /u01/app/oraInventory<br>
chown oracle:oinstall /u01/app/oraInventory<br>
chmod -R g+w /u01<br>
<br><br><br><br>
⑤Oracleユーザのリソース設定<br>
vi /etc/pam.d/login<br>
session    required     pam_limits.so

vi /etc/security/limits.conf<br>
oracle  soft  nproc   2047<br>
oracle  hard  nproc   16384<br>
oracle  soft  nofile  1024<br>
oracle  hard  nofile  65536<br>
oracle  soft  stack   10240<br>
oracle  hard  stack   32768<br>
<br><br><br><br>
※ここからはoracleユーザで実行<br>
⑥oracleユーザへスイッチし、環境変数設定<br>
su - oracle<br>
vi ~/.bash_profile<br>
umask 022<br>
export ORACLE_BASE=/u01/app/oracle<br>
<br><br><br><br>
⑦Oracle DB 12cをサイレントインストール<br>
./runInstaller -ignoreSysPrereqs -waitforcompletion -silent -responseFile /home/oracle/database/response/db_install.rsp

