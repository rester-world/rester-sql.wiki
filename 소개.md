## 개요
rester-sql은 데이터베이스를 Rest-API 통해 접근 할 수 있는 프레임워크이다.

## 도커
rester-sql은 도커를 기반으로 동작한다.

컨테이너를 생성은 [Docker-hub](https://hub.docker.com/r/rester/rester-sql)에서 이미지를 가져와서 사용 할 수 있고, [https://github.com/rester-world/rester-docker](https://github.com/rester-world/rester-sql)의 소스를 빌드하여 사용할 수 있다.

### 버전
| Docker Tag | Git Release | Nginx Version | PHP Version | Alpine Version |
|-----|-------|-----|--------|--------|
| latest/1.0 | Master Branch |1.14.0 | 7.2.4 | 3.7 |

## 자세한 예제와 설명은 아래를 참조
- [모듈 설정 파일](https://github.com/rester-world/rester-sql-sample/blob/master/docs/add_config_file.md)
- [프로시저 설정 파일](https://github.com/rester-world/rester-sql-sample/blob/master/docs/add_ini_file.md)
- [모듈 추가하기](https://github.com/rester-world/rester-sql-sample/blob/master/docs/add_module.md)
- [SQL형식의 프로시저 추가하기](https://github.com/rester-world/rester-sql-sample/blob/master/docs/add_sql_file.md)
- [PHP형식의 프로시저 추가하기](https://github.com/rester-world/rester-sql-sample/blob/master/docs/add_php_file.md)
- [인증 프로시저 추가하기](https://github.com/rester-world/rester-sql-sample/blob/master/docs/add_auth_file.md)
- [프로시저 호출]()