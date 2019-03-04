## 개요

rester-sql에서 사용되는 메서드는 POST이고, 이외의 메서드는 지원하지 않는다.

그리고 기본적으로 응답 메시지는 JSON 형식을 사용한다.

rester-sql의 url 구조:
```
http(s)://host:port/v1/module/procedure
```

## 구성
rester-sql은 모듈과 프로시저로 구성된다.

 - 기본 설정 파일: rester 동작이 필요한 기본적인 설정 정보
 - 모듈 : 프로시저의 묶음
 - 프로시저: SQL 처리를 위한 로직
   - PHP 형식의 프로시저 : 복잡한 SQL 처리를 위한 PHP 구문으로 구성된 로직
   - SQL 형식의 프로시저 : 하나의 트랜잭션으로 묶은 SQL 구문으로 구성된 로직

rester-sql의 폴더 구조:
```
┬ cfg ─ rester.ini
│
└ src ─ modules ┬ first module ┬ first procedure
                │              ├ second procedure
                │              ├    ...
                │
                ├ second module ┬ procedure
                │               ├   ...
                └       ...
 ```

## 기본 설정 파일 설명

기본 설정은 /cfg/rester.ini에 정의한다.

rester.ini 설명:
```
; rester 기본설정
[default]
timezone = Asia/Seoul
debug_mode = true

; restapi cache를 위한 redis server 정보
[cache]
host = cache.rester.kr
port = 6379
timeout = 60

; 1day = 60*60*24 = 86400
[session]
timeout = 86400

[database]
default[type] = mysql
default[host] = db.rester.kr
default[port] = 3306
default[user] = rester-sql
default[password] = rester-sql

default[database] = rester-sql

; 데이터베이스 접속 정보를 세션에서 받아옴
; db/info 에서 접속 정보를 반환해 주도록 프로그래밍 하면 됨
db2[type] = dynamic
db2[module] = dynamic_db_example
db2[proc] = info

; allows_origin : 접근허용 아이피 * 모든아이피 (,)로 구분함
[access_control]
allows_origin = *
```

### 항목 설명
- [default]
    - timezone: 서버의 타임존을 설정
    - debug_mode: PHP Debug 내용 표시 설정

debug_mode 활성화 :
```
{
    "success": true,
    "msg": [],
    "data": [
        {
            "welcome": "Hello RESTer world!! This is rester-sql examples."
        }
    ],
    "warning": [],
    "error": [],
    "error_trace": []
}
```

debug_mode 비 활성화 :
```
{
    "success": true,
    "msg": [],
    "data": [
        {
            "welcome": "Hello RESTer world!! This is rester-sql examples."
        }
    ]
}
```

- [cache] : Redis를 사용한 캐시 설정  
    - host: 호스트 정보 (Docker 사용 시: link 설정 정보)
    - port: 포트 정보
    - timeout: 캐시 유지 시간
    
- [session] : 로그인 세션 설정
    - timeout: 로그인 세션 만료 시간(단위: 초)
    
- [database] : 데이터베이스 설정
     - default[type, host, port, user, password, database] : 기본 데이터 베이스 정보(필수 입력)
     - dynamic 데이터베이스 설정
        - type: dynamic(필수)
        - module: dynamic 이 사용되는 모듈 설정
        - proc: dynamic 이 처리되는 프로시저 설정
     - 선택 입력: 데이터베이스를 추가 입력 가능

dynamic 데이터베이스 설정 예제 :
```
[database]
default[type] = mysql
default[host] = db.rester.kr
default[port] = 3306
default[user] = rester-sql
default[password] = rester-sql
default[database] = rester-sql

db2[type] = dynamic
db2[module] = dynamic_db_example
db2[proc] = info
```
     
slave 데이터베이스 추가 설정 예제 : 
```
[database]
default[type] = mysql
default[host] = db.rester.kr
default[port] = 3306
default[user] = rester-sql
default[password] = rester-sql
default[database] = rester-sql

slave[type] = mysql
slave[host = db.slave.rester.kr
slave[port] = 3306
slave[user] = rester-sql-slave
slave[password] = rester-sql-slave
slave[database] = rester-sql-slave
```

- [access_control] : 접근 허용 아이피 설정
    - allows_origin : 접근 허용 아이피 입력(필수 입력, *: 모든 아이피 허용)