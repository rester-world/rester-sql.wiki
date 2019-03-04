## 개요

rester-sql의 모듈은 유사한 기능을 독립적으로 구성하고, 재사용을 쉽게하기 위한 단위로써, 기능 동적을 수행하는 프로시저의 집합이다.

## 구성

모듈은 설정 파일과 프로시저 파일들로 구성된다.

```
modules ┬ first module ┬ config.ini
        │              ├ first procedure
        │              ├    ...
        │
        ├ second module ┬ config.ini
        │               ├ procedure
        │               ├   ... 
        └       ...
 ```

## 모듈 설정 파일

모듈 설정은 각각의 모듈에 config.ini에 정의한다. 

config.ini 설명:
```
; 기본설정
[common]
; 데이터베이스 설정값 : 없으면 default
; database = user

; check auth procedure
; default off
[auth]
auth = on

; used cache procedure
[cache]
select = 30
```
 - [common] : 해당 모듈의 데이터베이스 접속 정보를 구분하기 위한 설정
   - 설정값이 없으면 default를 사용
   
 - [auth] : 해당 모듈의 인증 기능을 사용하기 위한 설정
   - 설정값이 없으면 전체 프로시저가 off
 
 - [cache] : 해당 모듈의 cache 정보를 사용하기 위한 설정
   - 설정 값이 없으면 defalut를 사용

 - [access] : 모듈 접근 제한자 설정
   - 설정 값이 없으면 public
   - 접근 제한자는 아래와 같음
   
| 제한자 | 설명 |
|:---    |:---  |
| public | 전체 공개 |
| internal | 인스턴스(하나의 rester-sql 군) 내에서 접근 허용 |
| private | 모듈 내에서 접근 허용 |

## 간략한 예제

common 설정 예제:
```
[common]
database = user
```

auth 설정 예제:
```
[auth]
select = on
```
> select 프로시저에 인증기능을 설정

cache 설정 예제
```
[cache]
select = 30
```
> select 프로시저에 cache 30초를 설정