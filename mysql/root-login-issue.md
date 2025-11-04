# MySQL Root Login Issue — 해결 가이드

MySQL에서 아래 오류가 발생했을 때  
root 계정의 접근 권한을 복구하는 절차입니다.
## 🚨 증상

```bash
mysql -u root -p
# ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: YES)
```
## 해결 절차 요약
MySQL 완전 종료
인증 무시 모드(--skip-grant-tables)로 재실행
비밀번호 없이 접속
root 계정 인증 방식/비밀번호 재설정
정상 모드로 재시작
접속 확인
Workbench 연결 확인

## 1️⃣ MySQL 완전히 종료
```bash
sudo pkill -9 mysqld
```
확인:
```bash
ps aux | grep mysqld
```
`_mysql` 프로세스가 남아 있다면 PID 직접 종료:
```bash
sudo kill -9 [mysqld_PID]
sudo kill -9 [mysqld_safe_PID]
```
예시:
```bash
sudo kill -9 31746
sudo kill -9 31395
```

## 2️⃣ 인증 무시 모드로 MySQL 실행
```bash
sudo /usr/local/mysql/bin/mysqld_safe --skip-grant-tables --skip-networking &
```
로그에
`mysqld_safe Starting mysqld daemon with databases from /usr/local/mysql/data`
가 보이면 성공.

## 3️⃣ root로 접속 (비밀번호 없이)
```bash
mysql -u root
```
→ `mysql>` 프롬프트가 뜨면 접속 성공 🎯

## 4️⃣ root 계정 인증 방식 & 비밀번호 재설정
```bash
USE mysql;
UPDATE user SET plugin='mysql_native_password' WHERE user='root';
ALTER USER 'root'@'localhost' IDENTIFIED BY 'jimin0518!!';
FLUSH PRIVILEGES;
EXIT;
```
⚠️ `plugin='mysql_native_password'` 지정이 핵심 (Workbench 및 CLI 호환성 확보)

## 5️⃣ MySQL 완전히 종료 (다른 터미널에서)
```bash
sudo pkill -9 mysqld
```

## 6️⃣ 정상 모드로 MySQL 시작
```bash
sudo /usr/local/mysql/support-files/mysql.server start
```
확인:
```bash
sudo lsof -iTCP:3306 -sTCP:LISTEN
# mysqld ... TCP localhost:mysql (LISTEN)
```

## 7️⃣ root 로그인 테스트
```bash
mysql -u root -p # 비밀번호: jimin0518!!
```
`mysql>` 프롬프트가 뜨면 복구 성공

# Workbench 연결 설정
1) MySQL Workbench 실행
2) Local instance 3306 → 우클릭 → Edit Connection
3) 아래 항목 확인

| 설정 항목 | 값 |
|------------|----|
| Connection Method | Standard (TCP/IP) |
| Hostname | 127.0.0.1 *(❌ localhost 아님)* |
| Port | 3306 |
| Username | root |
| Password | jimin0518!! *(✔ Store in Keychain)* |

4) Test Connection 클릭
“Successfully made the MySQL connection” 메시지가 뜨면 완료!

# Workbench 연결 안 될 때
```bash
sudo pkill -9 mysqld
sudo pkill -f mysqld_safe
```
확인:
```bash
ps aux | grep mysqld
```
`_mysql` 프로세스가 남아 있으면 PID 직접 종료:
```bash
sudo kill -9 [PID_1]
sudo kill -9 [PID_2]
sudo kill -9 [PID_3]
```
다시 실행
```bash
sudo /usr/local/mysql/support-files/mysql.server start
```