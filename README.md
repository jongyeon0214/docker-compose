# 🐳 Docker Compose Healthcheck 실습

## 📋 목차
1. [Docker Compose 기초](#1-docker-compose-기초)
2. [Healthcheck 설정 (MySQL)](#2-healthcheck-설정-mysql)
3. [컨테이너 상태 검증](#3-컨테이너-상태-검증)
4. [Spring Boot + MySQL Healthcheck 연동](#4-spring-boot--mysql-healthcheck-연동)
5. [두 가지 Healthcheck 방식 비교 및 결론](#5-두-가지-healthcheck-방식-비교-및-결론)

---

## 1. Docker Compose 기초

Docker Compose는 여러 컨테이너를 `docker-compose.yml` 하나로 정의하고 한 번에 관리할 수 있는 도구입니다.

### 주요 명령어

| 명령어 | 설명 |
|--------|------|
| `docker compose up` | 서비스 생성 및 시작 |
| `docker compose up -d` | 백그라운드(detached) 모드로 시작 |
| `docker compose down` | 컨테이너 및 네트워크 제거 |
| `docker compose ps` | 실행 중인 서비스 목록 확인 |
| `docker compose logs` | 서비스 로그 확인 |

### 실습 - `docker compose up`

네트워크, 볼륨, 컨테이너가 순서대로 생성되는 것을 확인할 수 있습니다.

```bash
docker compose up
```

![docker compose up](images/image01.png)

- ✅ Network `02compose_mynet` Created
- ✅ Volume `02compose_db_data` Created
- ✅ Container `02compose-mydb-1` Recreated

### 실습 - `docker compose down`

컨테이너와 네트워크가 순서대로 제거됩니다. (볼륨은 기본적으로 유지됩니다)

```bash
docker compose down
```

![docker compose down](images/image02.png)

- ✅ Container `02compose-mydb-1` Removed
- ✅ Network `02compose_mynet` Removed

---

## 2. Healthcheck 설정 (MySQL)

### Healthcheck란?

Healthcheck는 Docker가 **컨테이너 내부의 애플리케이션이 정상적으로 동작하는지** 주기적으로 확인하는 기능입니다.  
단순히 프로세스가 실행 중인지를 넘어서, **실제 서비스가 응답 가능한 상태인지** 판단할 수 있습니다.

> 특히 MySQL처럼 **컨테이너 시작 후 실제 서비스 준비까지 시간이 걸리는 경우** 필수적입니다.  
> Spring Boot 등 의존 서비스가 DB가 완전히 뜨기 전에 연결을 시도하는 문제를 방지합니다.

### docker-compose.yml - healthcheck 블록 추가

vi 편집기로 docker-compose.yml 파일에 아래 `healthcheck` 블록을 추가합니다.

```bash
vi docker-compose.yml
```

```yaml
healthcheck:
  test: ["CMD-SHELL", "mysqladmin ping -h localhost -u root -p$$MYSQL_ROOT_PASSWORD || exit 1"]
  interval: 10s
  timeout: 5s
  retries: 10
  start_period: 30s
```

### Healthcheck 옵션 상세 설명

| 옵션 | 설정값 | 설명 |
|------|--------|------|
| `test` | `CMD-SHELL` | 쉘 명령어로 `mysqladmin ping`을 실행하여 DB 응답 여부 확인 |
| `interval` | `10s` | 10초마다 헬스체크 실행 |
| `timeout` | `5s` | 5초 내에 응답 없으면 실패 처리 |
| `retries` | `10` | 10번 연속 실패 시 `unhealthy` 상태로 전환 |
| `start_period` | `30s` | 컨테이너 시작 후 30초 동안은 실패해도 `retries` 카운트 제외 |


---

## 3. 컨테이너 상태 검증

### docker inspect로 Health 상태 확인

설정 후 docker compose up으로 컨테이너를 실행하고, docker inspect 명령으로 헬스 상태를 확인합니다.

```bash
docker inspect 02compose-db-1
```

![docker inspect healthy](images/image03.png)

### 결과 분석

```json
"State": {
    "Status": "running",
    "Running": true,
    "Health": {
        "Status": "healthy",    ← ✅ 정상 상태 확인
        "FailingStreak": 0      ← ✅ 실패 없음
    }
}
```

- `Status: "healthy"` → MySQL이 정상적으로 ping에 응답하고 있음을 확인
- `FailingStreak: 0` → 헬스체크 실패 횟수 0, 완전히 안정된 상태

---

## 4. Spring Boot + MySQL Healthcheck 연동

MySQL이 완전히 준비된 후에만 Spring Boot가 실행되도록  
**`docker-compose.yml` healthcheck** + **`wait-for-it.sh` (Dockerfile)** 방식을 함께 적용합니다.

### 프로젝트 파일 구조

```
02.compose/
├── docker-compose.yml
├── Dockerfile
├── step04_empApp-0.0.1-SNAPSHOT.jar
└── wait-for-it.sh
```

---

### Step 1. `wait-for-it.sh` 작성

DB 포트(3306)가 열릴 때까지 1초 간격으로 대기하다가, 열리면 Spring Boot를 실행하는 쉘 스크립트입니다.

```sh
#!/bin/sh
# wait-for-it.sh

host="$1"
shift
cmd="$@"

until nc -z ${host/:/ }; do
  >&2 echo "MySQL is unavailable - sleeping"
  sleep 1
done

>&2 echo "MySQL is up - executing command"
exec $cmd
```

| 구문 | 설명 |
|------|------|
| `nc -z {host} {port}` | `netcat`으로 TCP 포트 오픈 여부 확인 |
| `until` 루프 | 포트가 열릴 때까지 1초 간격으로 반복 |
| `exec $cmd` | 포트 확인 후 전달받은 명령어(`java -jar`) 실행 |

---

### Step 2. `Dockerfile` 작성

```dockerfile
FROM eclipse-temurin:17-jdk-alpine

# 빌드된 jar 및 wait-for-it.sh 복사
COPY step04_empApp-0.0.1-SNAPSHOT.jar app.jar
COPY wait-for-it.sh wait-for-it.sh

# 실행 권한 부여 및 netcat 설치 (Alpine 방식)
RUN chmod +x wait-for-it.sh
RUN apk add --no-cache netcat-openbsd

# db:3306이 열릴 때까지 대기 후 Spring Boot 실행
ENTRYPOINT ["./wait-for-it.sh", "db:3306", "--", "java", "-jar", "/app.jar"]
```

> 💡 Alpine 이미지는 `apt-get` 대신 `apk`를 사용합니다.  
> `netcat-openbsd` 패키지를 설치해야 `nc` 명령어를 사용할 수 있습니다.

---

### Step 3. `docker-compose.yml` 전체 구성

```yaml
services:
  db:
    image: mysql:8.0
    restart: always
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: fisa
      MYSQL_USER: user01
      MYSQL_PASSWORD: user01
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - spring-mysql-net
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -u root -p$$MYSQL_ROOT_PASSWORD || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

  app:
    build: .
    ports:
      - "8080:8081"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/fisa?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true
      SPRING_DATASOURCE_USERNAME: user01
      SPRING_DATASOURCE_PASSWORD: user01
    networks:
      - spring-mysql-net
    depends_on:
      db:
        condition: service_healthy   # ✅ db가 healthy 상태일 때만 app 컨테이너 시작

volumes:
  db_data:

networks:
  spring-mysql-net:
```

---

### Step 4. 실행 및 결과 확인

```bash
docker compose up 
```

![Spring Boot 실행 결과](images/image04.png)

로그 흐름을 순서대로 보면:

```
db-1  | MySQL Community Server - ready for connections.   ← ① MySQL 서비스 준비 완료
      | Container 02compose-db-1 Healthy                  ← ② Docker가 healthy 판정
app-1 | Connection to db 3306 port [tcp/mysql] succeeded  ← ③ wait-for-it.sh 포트 확인 성공
app-1 | MySQL is up - executing command                   ← ④ java -jar 실행 시작
app-1 | :: Spring Boot ::          (v3.5.10)              ← ⑤ Spring Boot 정상 기동
```

✅ **MySQL → Healthy 판정 → wait-for-it.sh 통과 → Spring Boot 실행**의 순서가 완벽하게 보장됩니다.

---

## 5. 두 가지 Healthcheck 방식 비교 및 결론

이번 실습에서는 DB 준비 완료를 기다리는 두 가지 방식을 **함께** 사용했습니다.

### 방식 비교

| 구분 | `docker-compose.yml` healthcheck | `wait-for-it.sh` (Dockerfile) |
|------|----------------------------------|-------------------------------|
| **동작 위치** | Docker 데몬 (Compose 레벨) | 컨테이너 내부 (앱 레벨) |
| **확인 방법** | `mysqladmin ping`으로 DB 실제 응답 확인 | `netcat`으로 TCP 포트 오픈 여부 확인 |
| **역할** | app 컨테이너 **시작 시점** 제어 | app 컨테이너 내 java 프로세스 **실행 타이밍** 제어 |
| **설정 위치** | `docker-compose.yml` | `Dockerfile` + `wait-for-it.sh` |
| **확인 수준** | DB 서비스 레벨 (mysqladmin ping 응답) | 네트워크 레벨 (포트 오픈 여부) |
| **의존성** | Docker Compose 내장 기능 | 쉘 스크립트 + netcat 패키지 |

---

### 두 방식의 실행 흐름

```
[1단계 - docker-compose.yml healthcheck]
MySQL 컨테이너 기동
    └→ 10초마다 mysqladmin ping 실행
        └→ ping 성공 → Status: "healthy"
            └→ depends_on condition 충족 → app 컨테이너 시작 허용

[2단계 - wait-for-it.sh]
app 컨테이너 내부 진입
    └→ nc 명령어로 db:3306 포트 1초 간격으로 확인
        └→ 포트 열림 확인 → "MySQL is up - executing command"
            └→ java -jar /app.jar 실행
```

---

### 각 방식을 단독으로 사용하면?

| 단독 사용 | 문제점 |
|-----------|--------|
| `healthcheck`만 사용 | app 컨테이너가 뜨는 시점은 제어되지만, 내부에서 java가 즉시 실행되므로 DB 초기화 타이밍에 따라 연결 실패 가능 |
| `wait-for-it.sh`만 사용 | `depends_on` `service_healthy` 조건이 없으면 app 컨테이너 자체가 DB보다 먼저 뜰 수 있어 대기 루프가 매우 길어질 수 있음 |
| **둘 다 사용** ✅ | **컨테이너 시작 순서 + 실제 실행 타이밍을 이중으로 보장** |

---

### 결론

 **`healthcheck`와 `wait-for-it.sh`는 서로 다른 레벨에서 동작하는 보완적인 도구입니다.**
>
> | 도구 | 역할 |
> |------|------|
> | `docker-compose.yml` healthcheck | **"언제 app 컨테이너를 시작할 것인가"** — Compose 레벨에서 기동 순서 제어 |
> | `wait-for-it.sh` (Dockerfile) | **"언제 java 프로세스를 실행할 것인가"** — 컨테이너 내부에서 실행 타이밍 제어 |
>
> 두 방식을 함께 사용하면 **"컨테이너 시작 순서"와 "프로세스 실행 타이밍"을 이중으로 보장**할 수 있으며,  
> 실무에서 컨테이너 간 의존성을 안정적으로 다루는 **가장 견고한 패턴**입니다.

---

## 📌 참고

- [Docker 공식 문서 - Healthcheck](https://docs.docker.com/compose/compose-file/05-services/#healthcheck)
- [Docker 공식 문서 - depends_on](https://docs.docker.com/compose/compose-file/05-services/#depends_on)
- [wait-for-it 원본 레포지토리](https://github.com/vishnubob/wait-for-it)