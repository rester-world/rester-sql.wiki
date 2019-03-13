##개요

Dynamic 형태의 데이터베이스를 지원하는 모듈은 개발 시점에서 정의되지 못하고, 운영 중 혹은 서비스 중인 모듈에서 데이터베이스가 추가될 때를 고려하여 설계된 구조이다.

예를 들어 아래와 같은 상황에서 사용된다.

사용자 가입 또는 추가될 때 마다 데이터베이스가 자동으로 생성되는 경우, 매번 모듈을 새로 만들어 추가된 데이터베이스가 처리되는 기능을 구현해야 하는 불편함이 있다.

이러한 경우, 사용자마다 생성된 데이터베이스의 정보를 호출 프로시저에 전달하게 하면 매번 모듈을 추가할 필요가 없어진다.

## 구성

[Dynamic 모듈 지정](https://github.com/rester-world/rester-sql/wiki/Structure)을 사용하게 되면 해당 모듈은 설정에서 정의된 프로시저에서 데이터베이스 정보를 가져온다.

Dynamic 데이터베이스 설정 예제 :
```
db2[type] = dynamic
db2[module] = dynamic_db_example
db2[proc] = info
```
위 예제에서는 info 프로시저를 통해 데이터베이스 정보를 가져오도록 설정되어 있음  

```
modules ┬ dynamic db module ┬ config.ini
        │                   ├ info procedure
        │                   └ call_db procedure
        └       ...
 ```
 위 와같은 구조에서 call_db.sql 프로시저를 호출하면 아래와 같은 절차로 동작한다.
 ```
 call_db 프로시저 호출 => info 프로시저 내부 호출 (데이터베이스 정보 가져오기) => call_db 프로시저 처리 => 결과 반환
 ``` 

## 간략한 예제

Dynamic 데이터베이스 모듈 설정 :
```
db2[type] = dynamic
db2[module] = dynamic_db_example
db2[proc] = info
```

config.ini 파일 설정 :
```
[common]
database = db2

[access]
info = private
```

- info 프로시저가 외부에서 접근하게되면 보안 문제가 발생하므로 private으로 접근을 제한

info 프로시저 정의 :
```
<?php
if(!defined('__RESTER__')) exit;

return [
    'type'=>'mysql',
    'host'=>'db2.rester.kr',
    'port'=>'3306',
    'user'=>'rester-sql2',
    'password'=>'rester-sql2',
    'database'=>'rester-sql2',
];
```
 - db2.rester.kr의 정보가 반환되도록 구현

call_db2.sql 프로시저 파일 정의 :
```
select *
FROM `rester-sql2`.db2_table
LIMIT 1
```
 - db2.rester.kr의 rester-sql2 데이터베이스에 있는 db2_tabe을 조회하는 예제