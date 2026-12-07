# 웹 서비스의 요청 처리 구조
## Forward Proxy · Reverse Proxy · L4/L7 · WebtoB · Tomcat · JEUS


## 1. Proxy란?

Proxy는 '대리인'이라는 뜻으로, 클라이언트와 서버 사이에서 통신을 중계하는 역할을 한다.

```text
일반 통신 : Client ──────────→ Server
Proxy 통신: Client → Proxy → Server
```

Proxy는 누구를 대신하느냐에 따라 Forward Proxy와 Reverse Proxy로 구분한다.

### Forward Proxy

**클라이언트를 대신하여 외부 서버에 요청하는 방식**이다.

```text
[회사 내부]                         [외부 인터넷]
직원 PC ──→ Forward Proxy ──────────→ 웹 서버
```

- 특정 외부 사이트 접근 제한
- 인터넷 접속 기록 및 보안 정책 관리
- 외부 서버에 클라이언트 IP 노출 최소화

예시: 회사 PC에서 외부 사이트에 접속할 때 사내 Proxy를 거쳐 접속하는 경우

### Reverse Proxy

**서버를 대신하여 클라이언트의 요청을 받고 내부 서버로 전달하는 방식**이다.

```text
[외부 사용자]       [서비스 제공자 측]
사용자 PC ─────────→ Reverse Proxy ──→ 내부 서버
```

- 내부 서버의 IP와 포트 노출 최소화
- URL에 따른 요청 분기(HTTP Proxy)
- 여러 서버로 요청 분산(Load Balancing)
- HTTPS 처리 및 접근 제어

예시: 사용자가 은행 홈페이지에 접속하면 WebtoB가 요청을 받아 내부 서버로 전달하는 경우

| 구분 | Forward Proxy | Reverse Proxy |
|---|---|---|
| 대리 대상 | 클라이언트 | 서버 |
| 주요 목적 | 외부 접근 통제 | 내부 서버 보호 및 요청 전달 |
| 활용 사례 | 사내 인터넷 접속 | 웹 서비스 접속 |

**핵심: Forward Proxy는 사용자를 대신하고, Reverse Proxy는 서버를 대신한다.**

---

## 2. L4와 Proxy의 차이

### Load Balancer란?

Load Balancer(로드밸런서)는 여러 서버에 트래픽을 분산하여 특정 서버에 부하가 집중되지 않도록 하는 역할을 한다.

```text
                         ┌─→ 서버 1
사용자 ──→ Load Balancer ├─→ 서버 2
                         └─→ 서버 3
```

서버 상태를 확인하는 Health Check를 활용하여 장애가 발생한 서버를 분산 대상에서 제외할 수도 있다.

### L4와 L7이란?

L4, L7은 OSI 7계층 중 어느 계층의 정보를 활용하여 통신을 처리하는지 나타낸다. 실무에서 'L4'라고 부르는 장비는 일반적으로 L4 로드밸런서를 의미한다.

- **L4 (Transport Layer, 전송 계층):** IP, Port, TCP/UDP 등의 정보를 기반으로 연결을 분산한다.
- **L7 (Application Layer, 응용 계층):** HTTP URL, Header 등의 요청 내용을 기반으로 요청을 분기하거나 분산한다.

| 구분 | L4 로드밸런서 | L7 로드밸런서 |
|---|---|---|
| 판단 기준 | IP, Port, TCP/UDP | URL, HTTP Header 등 |
| 처리 단위 | TCP 연결, UDP 흐름 등 | HTTP 요청 등 |
| URL에 따른 분기 | 불가능 | 가능 |
| 주요 용도 | 네트워크 연결 분산 | 요청 내용에 따른 분기 및 분산 |

### 예시: 은행 웹 서비스

```text
[L4: 동일 서비스의 여러 서버에 연결 분산]
                    ┌─→ WEB 서버 1 (443)
사용자 ──→ L4 ──────┤
                    └─→ WEB 서버 2 (443)

[L7: URL에 따라 다른 서버에 요청 전달]
                         ┌─ /login    ──→ 로그인 서버
사용자 ──→ HTTP Proxy ───┤
                         └─ /accounts ──→ 계좌조회 서버
```

L4는 일반적인 동작 기준으로 `/login`과 `/accounts`를 구분하지 않는다. L7은 HTTP 요청 내용을 확인할 수 있을 때 URL을 기준으로 분기할 수 있다. HTTPS의 URL을 확인하려면 해당 지점에서 TLS를 종료하는 등의 처리가 필요하다.

### 그럼 Reverse Proxy와 L4는 같은 것인가?

아니다. 구분하는 기준이 서로 다르다.

| 개념 | 구분 기준 |
|---|---|
| Forward / Reverse Proxy | 누구를 대신하는가? |
| L4 / L7 | 어느 네트워크 계층의 정보를 사용하는가? |
| Load Balancer | 여러 서버에 트래픽을 분산하는가? |

HTTP Reverse Proxy는 일반적으로 L7에서 동작하며 로드밸런싱 기능도 수행할 수 있다. 반면 L4에서도 TCP Proxy를 구현할 수 있고, 모든 L4 로드밸런서가 Proxy 방식으로 동작하는 것은 아니다.

**핵심: Proxy와 L4는 서로 다른 개념이지만 기능이 겹칠 수 있다.**

---

## 3. WEB 서버와 WAS의 차이

| 구분 | WEB 서버 | WAS (Web Application Server) |
|---|---|---|
| 주요 역할 | HTTP 요청 수신, 정적 파일 제공, 요청 전달 | 애플리케이션 실행 환경 제공 |
| 처리 예시 | HTML, CSS, JS, 이미지 | 로그인, 계좌조회, DB 연계 |
| 대표 제품 | WebtoB, Nginx, Apache HTTP Server | JEUS, Tomcat(웹 컨테이너) |

```text
                           ┌─→ 정적 파일 직접 반환 (이미지 등)
사용자 ──→ WEB 서버 ───────┤
                           └─→ WAS ──→ 애플리케이션 ──→ DB
```

WEB 서버가 요청을 전달하면 WAS에서 실행되는 애플리케이션이 업무 로직을 처리하고 결과를 반환한다.

WAS도 HTTP 요청과 정적 파일을 직접 처리할 수 있으므로 WEB 서버와 WAS를 반드시 분리해야 하는 것은 아니다.

---

## 4. WebtoB란?

WebtoB는 TmaxSoft에서 개발한 상용 WEB 서버이다. 사용자의 HTTP 요청을 받아 직접 처리하거나 내부 서버로 전달한다.

### 주요 기능

- HTTP/HTTPS 요청 처리
- HTML, 이미지 등 정적 파일 제공
- Reverse Proxy 및 로드밸런싱
- JEUS 등 WAS 연동

| 요청 예시 | 처리 방식 예시 |
|---|---|
| `/images/logo.png` | WebtoB에서 직접 파일 반환 |
| `/api/accounts` | WAS로 요청 전달 |

WebtoB는 Tomcat 등의 HTTP 서버에 Reverse Proxy 방식으로 요청을 전달할 수 있다. JEUS와는 전용 Connector를 통한 연동도 가능하다.

```text
WebtoB ── HTTP Reverse Proxy ──→ Tomcat / JEUS HTTP Listener
WebtoB ── 전용 Connector 연동 ──→ JEUS
```

**핵심: WebtoB는 요청을 받는 WEB 서버 제품이며, Reverse Proxy는 WebtoB가 수행할 수 있는 기능 중 하나이다.**

---

## 5. Tomcat과 JEUS

### Tomcat

Apache Software Foundation에서 제공하는 오픈소스 Java 웹 컨테이너이다.

- Servlet, JSP 등 Java 웹 기술 지원
- HTTP 요청을 받아 Java 웹 애플리케이션 실행
- Spring Boot의 대표적인 내장 웹 서버
- 별도 Tomcat에 WAR 배포도 가능

```text
java -jar app.jar → Spring Boot + 내장 Tomcat 기동
```

### JEUS

TmaxSoft에서 개발한 상용 WAS로, Java 웹 애플리케이션과 기업용 시스템 운영을 위한 다양한 기능을 제공한다.

- Jakarta EE 기반 엔터프라이즈 기능(지원 범위는 버전·에디션에 따라 다름)
- 트랜잭션 및 DB Connection Pool 관리
- 서버 및 세션 관리, 클러스터링
- 관리 콘솔, WebtoB 전용 연동 지원

### Tomcat vs JEUS

| 구분 | Tomcat | JEUS |
|---|---|---|
| 제공 형태 | Apache 오픈소스 | TmaxSoft 상용 WAS |
| 주요 성격 | Servlet 중심 웹 컨테이너 | 엔터프라이즈 WAS |
| 대표 실행 방식 | Spring Boot 내장 또는 외부 서버 배포 | 외부 WAS에 WAR 배포 |
| WebtoB 연동 | HTTP Reverse Proxy | 전용 Connector 또는 HTTP Reverse Proxy |
| 운영 기능 | 기본 기능 및 외부 라이브러리 활용 | 기업용 통합 운영 기능 제공 |

Tomcat도 Connection Pool이나 세션 클러스터링 등을 지원하며, 추가 라이브러리로 기업용 기능을 구현할 수 있다. 두 제품의 차이는 단순한 성능 차이가 아니라 **기본 제공 기능의 범위와 운영 방식**이다.

---

## 6. 전체 요청 처리 구조

```text
                    사용자 브라우저
                           │
                           ▼
                           L4
                  (서버 연결 분산)
                   /             \
                  ▼               ▼
               WebtoB 1        WebtoB 2
                (WEB)            (WEB)
                  │                │
                  ▼                ▼
              Tomcat/JEUS 1    Tomcat/JEUS 2
                (WAS)            (WAS)
                  │                │
                  └───────┬────────┘
                          ▼
                          DB
```

계좌조회 요청을 예로 들면 다음과 같다.

1. 사용자가 계좌조회 요청을 전송한다.
2. L4가 정상 동작 중인 WEB 서버 중 하나로 연결을 분산한다.
3. WebtoB가 요청을 확인하고 해당 WAS로 전달한다.
4. Tomcat 또는 JEUS에서 실행 중인 애플리케이션이 업무 로직을 수행하고 DB를 조회한다.
5. 조회 결과가 사용자의 연결을 통해 반환된다.

> 위 그림은 이중화된 서버의 구성 예시이다. 실제로는 L4가 WAS 앞에 위치할 수도 있고, 여러 WEB 서버가 동일한 WAS 그룹에 연결될 수도 있다. L4와 WEB 서버 모두 필수 구성은 아니다.

---

## 7. 핵심 정리

| 구성요소 | 핵심 역할 |
|---|---|
| Forward Proxy | 클라이언트를 대신하여 요청 |
| Reverse Proxy | 서버를 대신하여 요청 수신 및 전달 |
| L4 로드밸런서 | IP, Port 등을 기반으로 연결 분산 |
| L7 로드밸런서 | HTTP 요청 내용 등을 기반으로 분기 및 분산 |
| WebtoB | HTTP 요청 수신, 정적 파일 제공 및 요청 전달 |
| Tomcat | Java 웹 애플리케이션 실행 환경 제공 |
| JEUS | Java 웹 애플리케이션 실행 및 기업용 운영 기능 제공 |

**L4는 연결을 분산하고, WebtoB는 요청을 받아 전달하며, Tomcat 또는 JEUS에서 실행되는 애플리케이션이 실제 업무를 처리한다.**
