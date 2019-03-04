## 개요

프로시저는 개별적인 기능을 의미한다. 또한 각각의 프로시저의 파라미터를 확인하는 기능을 추가하는 것이 가능하다. 

## 구성

프로시저는 프로시저를 정의한 파일과 verify ini 파일로 구성된다. 

프로시저의 기능 정의는 PHP 또는 SQL 파일로 정의할 수 있다.

verify ini 파일은 선택 입력 항목이다.


```
first module ┬ first.ini
             ├ first.php
             ├ second.ini
             ├ second.sql
             ├ third.php
             ├    ...
 ```
 
## Verify 설정 파일

Verify 는 프로시저 명과 동일한 이름으로 ini 파일로 정의한다.

ini 파일 형식:
```
[변수이름]
설정타입 = 값
```

설정 타입 종류:

| 설정 타입 | 종류                             | 사용 조건                     | 값      |
|:--------  |:--------                         |:--------                      |:--------|
| type      | 타입 설정                        | 필수입력                      | regexp, function, filter, id, bool.. etc..
| require   | 필수 입력 설정                   | 없음                          | true or false
| default   | 기본 값 설정                     | 없음                          | 제한 없음
| regexp    | 정규표현식 설정                  | regexp type 입력 시 필수 입력 | 정규표현식 문법
| options   | PHP filter 함수에 대한 option 값 | filter type 입력 시 필수 입력 | [참고](http://php.net/manual/en/filter.filters.php)


type 설정 값:

| 종류     | 설명                                       |
|:-------- |:--------                                   |
| regexp   | 정규표현식으로 조건 설정                   |
| function | 사용자 정의 함수의 조건                    |
| filter   | [PHP filter 함수](http://php.net/manual/en/filter.filters.php)에 대한 조건  |
| id       | ID 형식 조건 검사                          |
| bool     | bool 형식 조건 검사                        |
| boolean  | boolean 형식 조건 검사                     |
| datetime | datetime 형식 조건 검사                    |
| date     | date 형식 조건 검사                        |
| time     | tile 형식 조건 검사                        |
| array    | array 형식 조건 검사                       |
| filename | filename 형식 조건 검사                    |
| token    | token 형식 조건 검사                       |
| module   | 모듈 형식 조건 검사                        |
| key      | key 형식 조건 검사                         |
| number   | 숫자 형식 조건 검사                        |
| mime     | 미디어 타입 조건 검사                      |
| string   | 문자 형식 조건 검사                        |
| json     | json 형식 조건 검사                        |
| url      | url 형식 조건 검사                         |
| email    | email 형식 조건 검사                       |
| html     | html 형식 조건 검사                        |

ini 파일 예제:
```
[start]
type = number
default = 0

[rows]
type = number
default = 10
```
