### ubuntu mysql install 
```bash
sudo apt-get update
sudo apt-get install mysql-server
service mysql start
```
### password 
```bash
mysql_secure_installation
```

```
mysql -u root mysql
```
### 사용자생성(모든권한)
```
CREATE USER '사용자'@'%' IDENTIFIED BY '패스워드';
GRANT ALL PRIVILEGES ON *.* TO '사용자'@'%';
```

### 특정 DB & 로컬에서만 접근
```
GRANT ALL PRIVILEGES ON 디비.* to '사용자'@'localhost';

```
### db생성
```
CREATE DATABASE 디비명;

# 기존 DB charset 변경
ALTER DATABASE your_database_name CHARACTER SET utf8 COLLATE utf8_general_ci;
# 기존 테이블
ALTER TABLE your_table_name CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
```

### 설정
```
vi /etc/mysql/mysql.conf.d/mysqld.cnf

[mysqld]
# utf-8
collation-server = utf8_general_ci
character-set-server = utf8
skip-character-set-client-handshake
# 원격 허용
bind-address            = 0.0.0.0

```
### 재시작
```
service mysql restart
```


### mysql 제거
```
sudo apt-get remove --purge mysql-server mysql-client mysql-common
sudo apt-get autoremove
sudo apt-get autoclean
sudo rm -rf /var/lib/mysql
sudo rm -rf /etc/mysql
```

```
jdbc:mysql://localhost:3306/test?useUnicode=true&characterEncoding=utf8
```