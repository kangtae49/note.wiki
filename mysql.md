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
mysql --user=root mysql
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
```
