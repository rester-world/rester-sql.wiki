## 개요

인증 기능을 사용하여 프로시저의 접근을 제한하는 것이 가능한다.

인증 기능은 Token을 발급받고, 프로시저를 호출할 때 발급된 Token을 전달하여 인증하는 방식을 사용한다.

인증 기능으로 제한된 프로시저 접근 절차:
```
Login 프로시저 호출  -> Token 발급           -> 접근 제한 프로시저 호출  -> 결과 응답
 - session_id 입력      - session_id 반환       - token 입력
                        - token 반환
```
  
이를 위해서는 캐시 서버가 지원되야하며, 캐시 서버는 Redis를 사용한다. 

Redis는 [메인](https://github.com/rester-world/rester-sql/wiki)에서의 설명과 같이 기본적으로 Docker를 사용하여 동작되고 있다. 

만약 Docker를 사용하지 않는 환경에서 인증 기능을 사용하기 위해서는 별도로 구동된는 Redis 서버가 필요하다.

## Token

Token은 랜덤으로 xx자로 구성된 문자열로 구성되고, Redis에서 session_id와 token 쌍으로 관리된다.

Token은 로그인 절차(Login을 위한 프로시저)를 통해 생성할 수 있다.

Login 프로시저의 예제:
```
<?php use rester\sql\rester;
use rester\sql\session;

if(!defined('__RESTER__')) exit;

$id = rester::param('session_id');
$token = session::set($id);

return array(
    'session_id'=>$id,
    'token'=>$token
);
```
※ 프로시저에 session::set($id)를 호출하게 되면, Token이 발급된다.

아래는 Redis에서 관리되는 Token의 형태를 도시화한 것이다.

Redis에서 관리되는 Token 정보 예제:

| Session ID(Key) | Token(Value) |
|:-----  |:-----   |
|        |         |

## Token 만료 기간 설정

Token은 세션을 의미하므로 일정 기간이 지나면 만료되어 삭제된다.

삭제된 Token으로 제한된 프로시저를 호출하게되면 접근을 제한한다.

Token의 만료 기간 설정은 [기본 설정 파일](https://github.com/rester-world/rester-sql/wiki/Structure)에서 정의한다.

아래는 Token 만료 기간을 하루로 설정한 예제이다. 입력 값은 초 단위로 입력한다.

Token 만료 시간을 하루로 설정한 파일 예제:
```
; 1day = 60*60*24 = 86400
[session]
timeout = 86400
```


## 접근 제한 프로시저

접근 제한 프로시저는 [모듈 설정 파일](https://github.com/rester-world/rester-sql/wiki/Module)에서 정의한다.

아래는 auth 프로시저를 접근 제한 프로시저로 정의한 예제이다.

auth 프로시저에 대한 접근 제한을 위한 config.ini 파일 예제:
```
; check auth procedure
; default off
[auth]
auth = on
```