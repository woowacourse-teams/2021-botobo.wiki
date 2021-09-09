## SLAVE 인스턴스에 데이터베이스 설치하기

MASTER 데이터베이스인 main-db의 maria db 버전
이 버전과 같거나 높은 버전의 maria db를 SLAVE 데이터베이스를 설치해야한다.
```shell
$ mysql --version
mysql  Ver 15.1 Distrib 10.4.21-MariaDB, for debian-linux-gnu (x86_64) using readline 5.2
```
### 순서
1. main-db-slave1 이라는 이름으로 ec2 인스턴스를 생성하였다.
2. DB 설치 전 timezone을 KST로 설정하였다.
```shell
$ sudo ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
$ date
Fri Sep 10 00:20:18 KST 2021
```
3. apt 업데이트, 업그레이드한다.
```shell
$ sudo apt update && sudo apt-get -y upgrade
```
4. marai db 설치
```shell
$ sudo apt-get install -y mariadb-server
```
5. maria db 버전 확인
```shell
$ mysql --version;
mysql  Ver 15.1 Distrib 10.1.48-MariaDB, for debian-linux-gnu (x86_64) using readline 5.2
```
6. root 패스워드 변경
```shell
$ sudo mysql -u root
[mysql]> use mysql;
[mysql]> update user set password=password('원하는 비밀번호') where user='root';
[mysql]> update user set plugin='mysql_native_password' where user='root';
[mysql]> flush privileges;
```