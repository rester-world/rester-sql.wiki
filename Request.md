## 개요

프로시저에서 다른 프로시저를 호출 하는 기능을 제공한다.

이와 같은 기능은 코드의 재활용을 가능하게 할 뿐만아니라, 외부에 노출 되는 프로시저와 노출되지 않는 프로시저를 구분할 수 있다. 

## 구성
```
modules ┬ first module ┬ config.ini
        │              ├ first procedure -> call second procedure
        │              ├ second procedure
        │
        ├ second module ┬ config.ini
        │               ├ procedure -> call first module's second procedure
        │               ├   ... 
        └       ...
 ```

다음은 같은 모듈에서 프로시저를 호출하는 예제와 다른 모듈의 프로시저를 호출하는 예제이다.

Call procedure 예제:
 ```
<?php
if(!defined('__RESTER__')) exit;
return request_procedure('access_private');
 ```
※ request_procedure 함수를 사용하면 같은 모듈 내의 프로시저를 호출한다.

Call Module 예제:
 ```
<?php
if(!defined('__RESTER__')) exit;
return request_module('access_level_example','access_internal');
 ```
※ request_module 함수를 사용하면 다른 모듈의 프로시저를 호출한다.

## 접근 제한자

프로시저의 접근을 제한하기 위해서 접근 제한자를 설정할 수 있다.

접근 제한자 항목은 다음과 같다.

| 항목 | 설명|
|:----- |:----- |
| private | 모듈 내에서의 접근 허용 |
| internal | 내부 접근 허용 |
| public | 내/외부 모든 접근 허용 |

접근 제한자의 설정은 [모듈 설정 파일](https://github.com/rester-world/rester-sql/wiki/Module)에서 한다.

다음은 접근 제한자를 사용한 예제이다.

```
modules ┬ access_level_example ┬ config.ini
        │                      ├ access_internal
        │                      ├ access_private
        │                      └ call_private
        │
        └ access_level_example ┬ call_internal
                               └ call_private
 ```

access_level_example의 config.ini 내용:
```
[access]
access_private = private
access_internal = internal
```

위 예제에서 access_private 프로시저는 private로, access_internal 프로시저는 internal로 설정되었다.

나머지는 프로시저의 경우 public(기본값)이다.

access_level_example의 call_private 예제:
```
<?php
if(!defined('__RESTER__')) exit;
return request_procedure('access_private');
```
같은 모듈의 access_private 프로시저를 호출한 예제로, 해당 프로시저가 private로 설정되어 있지만, 같은 모듈에서 호출된 경우이므로 정상적으로 동작한다.

access_level_example2의 call_private 예제:
```
<?php
if(!defined('__RESTER__')) exit;
return request_module('access_level_example','access_private');
```
access_level_example의 access_private가 private로 설정되어 있으므로, 위 예제에서는 오류가 발생된다. 

access_level_example2의 call_internal 예제:
```
<?php
if(!defined('__RESTER__')) exit;
return request_module('access_level_example','access_internal');
```
access_level_example의 access_internal은 internal로 설정되어 있으므로, 다른 모듈의 프로시저에서 호출되었지만 정상적으로 동작한다.