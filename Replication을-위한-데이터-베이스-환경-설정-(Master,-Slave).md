## Slave 인스턴스에 데이터베이스 설치하기

Master 데이터베이스인 main-db의 maria db 버전
이 버전과 같거나 높은 버전의 maria db를 SLAVE 데이터베이스를 설치해야한다.
```shell
$ mysql --version
mysql  Ver 15.1 Distrib 10.4.21-MariaDB, for debian-linux-gnu (x86_64) using readline 5.2
```
### 순서
**1. main-db-slave1 이라는 이름으로 ec2 인스턴스를 생성하였다.**
**2. DB 설치 전 timezone을 KST로 설정하였다.**
```shell
$ sudo ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
$ date
Fri Sep 10 00:20:18 KST 2021
```
**3. apt 업데이트, 업그레이드한다.**
```shell
$ sudo apt update && sudo apt-get -y upgrade
```
**4. marai db 설치**
```shell
$ sudo apt-get install -y mariadb-server
```
**5. maria db 버전 확인**
```shell
$ mysql --version;
mysql  Ver 15.1 Distrib 10.1.48-MariaDB, for debian-linux-gnu (x86_64) using readline 5.2
```
**6. root 패스워드 변경**
```shell
$ sudo mysql -u root
[mysql]> use mysql;
[mysql]> update user set password=password('원하는 비밀번호') where user='root';
[mysql]> update user set plugin='mysql_native_password' where user='root';
[mysql]> flush privileges;
```

## Master 인스턴스 설정하기

**1. my.cnf 에 아래 설정을 추가한다.**
```shell
$ sudo vi /etc/mysql/my.cnf
```
```shell
[mysqld]
log-bin = mysql-bin
server-id = 1
binlog_format = row
expire_logs_days = 30
```
mysql-bin: binary log의 파일명<br>
server-id: master와 slave의 값만 다르면 됨, 아무 숫자나 사용 가능<br>
binlog_format: 유형을 선택한다(STATEMENT, ROW, MIXED 중 선택)<br>
expire_logs_days: 보관기간 설정<br><br>
**2. maria db 재시작**
```shell
$ sudo service mysqld restart
```
**3. mysql 접속**
**4. Slave에서 접속할 계정 생성**
```shell
[mysql] grant replication slave on *.* to 'slave_db'@'%' identified by '비밀번호!';
```
**5. binary log 파일명과 위치를 기억해두기 (주의. DB 재시작시 File과 Position 변경 가능성 있음)**
```shell
[mysql] show master status;
```
#### 이미지 넣기

## mysqldump를 사용하여 데이터 전달하기
Master 데이터베이스에 이미 데이터들이 있는 상태이기 때문에 mysqldump를 이용해서 Slave로 옮겨줘야한다.

**1. Master 인스턴스 - 덤프 파일 만들기**
```shell
$ sudo mysqldump -u root -p --databases botobo > dumpbotobo.sql
```
botobo: 데이터베이스명<br>
dumpbotobo.sql: 파일 이름<br><br>
**2. Master -> Slave 로 dump 파일 전송**
만약, scp가 안 먹히면 접속할 권한이 없는 거니까 뚤어주기
```shell
$ scp /home/ubuntu/dumpbotobo.sql  ubuntu@[slave-ip]:/home/ubuntu/.
```
3. Slave 로 접속 -> mysql 접속 -> 원하는 이름으로 데이터베이스 만들기
```shell
[mysql] CREATE DATABASE [데이터베이스 이름] DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
```
4. Slave 에 dump 파일 실행하고 확인하면 데이터가 옮겨져 있을거임
```shell
$ sudo mysql -u root -p [데이터베이스 이름] < dumpbotobo.sql
```