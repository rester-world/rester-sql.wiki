## **개요
RESTful를 기반으로 데이터베이스를 사용하는 프레임워크이다.

이외에 Redis를 사용한 Cache 기능과 인증 기능, 다중 데이터베이스 접근 기능 등을 제공한다.

## Docker

Rester-sql은 기본적으로 Docker를 기반으로 운영되도록 설계되었다.
 
Docker 이미지는 [Rester-docker](https://hub.docker.com/r/rester/rester-docker)에 Rester-sql의 프레임워크를 올려서 동작한다.

### Dockerfile
```
FROM rester/rester-docker
MAINTAINER Woong-Gi Jeon<jeon.wbbi@gmail.com>

RUN mkdir /var/www/cfg

ADD cfg /var/www/cfg
ADD src /var/www/html
ADD default.conf /etc/nginx/sites-available/default.conf

VOLUME ["/var/www/cfg"]
VOLUME ["/var/www/html/modules"]
```

### 버전
|  Nginx Version | PHP Version | Alpine Version |
|------|--------|--------|
| 1.14.0 | 7.2.4 | 3.7 |**

### 링크
- [Rester-sql Dockerhub 바로가기](https://hub.docker.com/r/rester/rester-sql)