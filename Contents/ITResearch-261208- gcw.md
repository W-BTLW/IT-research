# Cookie 및 JSESSIONID 동작 방식 조사

## 1. Cookie란?

### 1.1 개념

Cookie란 웹 브라우저(Client)에 저장되는 작은 데이터로,
Client와 Server 간 상태 정보를 유지하기 위해 사용된다.

HTTP 프로토콜은 기본적으로 Stateless(무상태) 특성을 가지므로
이전 요청과 현재 요청 간의 상태를 자체적으로 기억하지 않는다.

이를 보완하기 위해 Cookie를 활용하여 사용자를 식별하거나
이전 요청과의 연속성을 유지할 수 있다.

### 1.2 주요 사용 목적

- 사용자 로그인 상태 유지
- 사용자 및 세션 식별
- 사용자 환경설정 저장
- 방문 이력 및 사용자 행동 분석
- 장바구니 정보 식별
- 개인화 서비스 제공

### 1.3 Cookie 구성 요소

| 항목 | 설명 |
|---|---|
| Name | Cookie의 이름 |
| Value | Cookie에 저장되는 값 |
| Domain | Cookie를 전송할 수 있는 도메인 범위 |
| Path | Cookie를 전송할 수 있는 URL 경로 범위 |
| Expires | Cookie 만료 일시 |
| Max-Age | Cookie 유지 시간(초 단위) |
| Secure | HTTPS 통신에서 Cookie 전송 |
| HttpOnly | JavaScript를 통한 Cookie 직접 접근 제한 |
| SameSite | Cross-Site 요청 시 Cookie 전송 정책 |

### 1.4 Cookie 설정 예시

```http
Set-Cookie: JSESSIONID=ABC123; Path=/; Secure; HttpOnly; SameSite=Lax
```

- Name : JSESSIONID
- Value : ABC123
- Path : /
- Secure : HTTPS 요청에서 전송
- HttpOnly : JavaScript를 통한 직접 접근 제한
- SameSite : 일부 Cross-Site 요청에서 전송 제한

Domain이 명시되지 않은 경우 기본적으로 Cookie를 발급한
호스트에 한하여 Cookie가 전송된다.

---

## 2. Session이란?

### 2.1 개념

Session이란 Server에서 사용자의 상태 정보를 유지하기 위한
논리적인 데이터 저장 공간이다.

Client는 Session ID를 보유하고,
Server는 해당 Session ID를 기준으로 사용자 정보를 조회한다.

### 2.2 Cookie와 Session의 차이

| 구분 | Cookie | Session |
|---|---|---|
| 저장 위치 | Client(브라우저) | Server 측 저장소 |
| 저장 정보 | 식별자, 사용자 설정 등 | 로그인 정보, 사용자 상태 등 |
| 관리 주체 | 브라우저 및 Server | Server |
| HTTP 전송 | 조건에 따라 요청 시 전송 | 실제 세션 데이터는 전송하지 않음 |
| 만료 기준 | Expires, Max-Age 등 | Session Timeout, 로그아웃 등 |
| 주요 목적 | 상태 유지 및 정보 전달 | 사용자별 상태 정보 관리 |

### 2.3 Cookie와 Session의 관계

```text
[ Client / Browser ]              [ Server / WAS ]

 Cookie                            Session Storage
 +-------------------+             +------------------------+
 | JSESSIONID=ABC123  |------------>| Session ID : ABC123    |
 +-------------------+             | USER_ID    : USER01    |
                                   | LOGIN_YN   : Y         |
                                   | ROLE       : USER      |
                                   +------------------------+
```

Client는 사용자의 전체 로그인 정보를 매 요청마다 전송하는 것이
아니라 Session ID를 전송한다.

Server는 해당 Session ID와 매핑된 Session 정보를 조회하여
사용자의 상태를 확인한다.

---

## 3. JSESSIONID란?

### 3.1 개념

JSESSIONID는 Java Servlet 기반의 웹 애플리케이션에서
사용자의 HTTP Session을 식별하기 위해 사용하는
기본 Session Cookie 명칭이다.

Tomcat, JEUS 등 Java 기반 WAS에서 HTTP Session을
관리하는 데 사용되며, 설정에 따라 다른 명칭으로 변경할 수 있다.

JSESSIONID 자체에 사용자의 로그인 정보가 저장되는 것이 아니라,
Server에 저장된 Session을 식별할 수 있는 고유한 값이 저장된다.

### 3.2 주요 역할

- Client와 Server 간 Session 식별
- 동일 사용자의 연속적인 HTTP 요청 식별
- 로그인 상태 및 사용자 정보 유지
- WAS 환경에서 사용자별 Session 관리
- 설정에 따른 Session Clustering 및 Sticky Session 연계

### 3.3 Cookie와 JSESSIONID의 관계

Cookie는 데이터를 저장하고 전달하는 수단이며,
JSESSIONID는 Cookie의 이름 중 하나이다.

```text
Cookie
 |
 +-- JSESSIONID = ABC123
 +-- LANGUAGE   = KO
 +-- THEME      = DARK
 +-- POPUP_YN   = N
```

즉, Cookie와 JSESSIONID는 서로 독립적인 기술이 아니라,
JSESSIONID를 Cookie라는 수단을 통해 전달하는 관계이다.

---

## 4. HTTP Request / Response 동작 방식

### 4.1 최초 요청

Client가 Server에 최초로 접속하는 경우,
기존에 발급받은 JSESSIONID가 없다면
해당 요청에는 JSESSIONID가 포함되지 않는다.

[HTTP Request]

```http
GET /main HTTP/1.1
Host: www.example.com
```

Server는 애플리케이션에서 Session 생성이 필요한 경우
신규 Session 및 Session ID를 생성한다.

※ 최초 접속 시 반드시 Session이 생성되는 것은 아니며,
  애플리케이션의 Session 생성 여부에 따라 달라진다.

### 4.2 최초 응답

Server는 생성된 Session ID를 Set-Cookie 응답 헤더를 통해
Client에게 전달한다.

[HTTP Response]

```http
HTTP/1.1 200 OK
Set-Cookie: JSESSIONID=ABC123; Path=/; Secure; HttpOnly
Content-Type: text/html
```

Client는 응답받은 Cookie를 브라우저에 저장한다.

### 4.3 이후 요청

Client는 동일한 Cookie 전송 조건에 해당하는 요청을 수행할 때
저장된 JSESSIONID를 Cookie 요청 헤더에 자동으로 포함한다.

[HTTP Request]

```http
GET /mypage HTTP/1.1
Host: www.example.com
Cookie: JSESSIONID=ABC123
```

Server는 전달받은 JSESSIONID를 기준으로
기존에 생성된 Session 정보를 조회한다.

Session이 유효한 경우 기존 사용자 상태를 유지한다.

### 4.4 이후 응답

기존 Session을 정상적으로 사용하는 경우,
Server가 매 요청마다 Set-Cookie를 반환할 필요는 없다.

[HTTP Response]

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

다만 아래와 같은 경우 Set-Cookie가 다시 반환될 수 있다.

- 신규 Session 생성
- Session 만료 이후 재생성
- 로그인 성공 이후 Session ID 변경
- Cookie 속성 변경
- 로그아웃에 따른 Cookie 삭제 처리

### 4.5 전체 통신 흐름

```text
Client / Browser                         Server / WAS
       |                                       |
       |  1. 최초 HTTP Request                |
       |-------------------------------------->|
       |                                       |
       |                       2. Session 생성 |
       |                          ID : ABC123  |
       |                                       |
       |  3. HTTP Response                     |
       |  Set-Cookie: JSESSIONID=ABC123         |
       |<--------------------------------------|
       |                                       |
       |  4. Cookie 저장                       |
       |                                       |
       |  5. 이후 HTTP Request                 |
       |  Cookie: JSESSIONID=ABC123             |
       |-------------------------------------->|
       |                                       |
       |                       6. Session 조회 |
       |                          ID : ABC123  |
       |                                       |
       |  7. HTTP Response                     |
       |<--------------------------------------|
       |                                       |
```

### 4.6 Request와 Response의 Cookie 헤더 차이

| 구분 | Request | Response |
|---|---|---|
| 헤더 명칭 | Cookie | Set-Cookie |
| 전송 방향 | Client -> Server | Server -> Client |
| 주요 역할 | 저장된 Cookie 전달 | Cookie 생성, 변경, 삭제 요청 |
| Path 정보 | 포함하지 않음 | 설정 가능 |
| Domain 정보 | 포함하지 않음 | 설정 가능 |
| Secure 정보 | 포함하지 않음 | 설정 가능 |
| HttpOnly 정보 | 포함하지 않음 | 설정 가능 |
| SameSite 정보 | 포함하지 않음 | 설정 가능 |

---

## 5. Cookie Domain 및 Path 동작 방식

### 5.1 Domain

Domain은 해당 Cookie가 전송될 수 있는
호스트의 범위를 지정하는 속성이다.

[설정 예시]

```http
Set-Cookie: JSESSIONID=ABC123; Domain=example.com; Path=/
```

| 요청 주소 | 전송 여부 |
|---|---|
| example.com | O |
| www.example.com | O |
| api.example.com | O |
| other.com | X |

Domain을 지정하지 않는 경우에는 기본적으로
Cookie를 발급한 호스트에만 전송된다.

이를 Host-Only Cookie라고 한다.

Cookie는 포트 번호를 기준으로 구분되지 않으므로,
동일 호스트의 서로 다른 포트에서도 전송 조건을 충족하면
동일한 Cookie가 전달될 수 있다.

### 5.2 Path

Path는 해당 Cookie가 전송될 수 있는
URL 경로 범위를 지정하는 속성이다.

#### Path=/ 설정

```http
Set-Cookie: JSESSIONID=ROOT123; Path=/
```

| 요청 경로 | 전송 여부 |
|---|---|
| / | O |
| /main | O |
| /abc | O |
| /abc/main | O |
| /xyz/main | O |

Path=/인 경우 동일 호스트의 모든 URL 경로에 대하여
Cookie가 전송될 수 있다.

#### Path=/abc 설정

```http
Set-Cookie: JSESSIONID=ABC456; Path=/abc
```

| 요청 경로 | 전송 여부 |
|---|---|
| / | X |
| /main | X |
| /abc | O |
| /abc/ | O |
| /abc/main | O |
| /abcd | X |
| /xyz/main | X |

Path=/abc인 경우 /abc 및 해당 하위 경로에 대해서만
Cookie가 전송된다.

단순 문자열 앞부분의 일치 여부만 판단하는 것이 아니므로
/abcd 경로에는 Path=/abc인 Cookie가 전송되지 않는다.

※ Path는 Cookie의 전송 범위를 제한하기 위한 속성이며,
  애플리케이션 간 완전한 보안 격리를 보장하지 않는다.

### 5.3 Path의 판단 기준

Cookie의 Path는 브라우저에서 요청하는 URL 경로를 기준으로
판단하며, WAS 내부의 물리적인 디렉토리 경로를 의미하지 않는다.

예를 들어 Reverse Proxy를 통해 URL이 변경되는 경우

```text
[ Browser ]
     |
     | https://www.example.com/abc/main
     |
     v
[ Nginx / Reverse Proxy ]
     |
     | http://was-server/main
     |
     v
[ WAS ]
```

브라우저는 WAS 내부에서 처리하는 /main이 아니라
실제 요청 URL인 /abc/main을 기준으로
전송할 Cookie를 판단한다.

---

## 6. 동일 도메인 내 복수 JSESSIONID 동작 방식

### 6.1 발생 구조

동일한 도메인에서 서로 다른 Context Path를 사용하는
복수의 애플리케이션이 운영되는 환경을 가정한다.

```text
www.example.com
 |
 +-- /                  : A 시스템
 |
 +-- /abc               : B 시스템
```

각 시스템에서 아래와 같이 JSESSIONID를 발급한다.

[A 시스템 Response]

```http
Set-Cookie: JSESSIONID=AAA; Path=/; HttpOnly
```

[B 시스템 Response]

```http
Set-Cookie: JSESSIONID=BBB; Path=/abc; HttpOnly
```

### 6.2 브라우저 내 Cookie 저장 상태

| Name | Value | Domain | Path |
|---|---|---|---|
| JSESSIONID | AAA | www.example.com | / |
| JSESSIONID | BBB | www.example.com | /abc |

일반적인 비파티션 Cookie는 Name, Domain, Path 등의
저장 범위를 기준으로 구분된다.

따라서 동일한 Name을 사용하더라도 Path가 서로 다른 경우
브라우저에 별개의 Cookie로 저장될 수 있다.

### 6.3 Root 경로 요청

[요청 URL]

```text
https://www.example.com/main
```

[HTTP Request]

```http
GET /main HTTP/1.1
Host: www.example.com
Cookie: JSESSIONID=AAA
```

Path=/인 Cookie만 전송된다.

Path=/abc인 Cookie는 요청 경로와 일치하지 않으므로
전송 대상에 포함되지 않는다.

### 6.4 /abc 경로 요청

[요청 URL]

```text
https://www.example.com/abc/main
```

[HTTP Request]

```http
GET /abc/main HTTP/1.1
Host: www.example.com
Cookie: JSESSIONID=BBB; JSESSIONID=AAA
```

/abc/main은 Path=/ 및 Path=/abc 조건을 모두 충족하므로
두 개의 JSESSIONID가 동시에 전송될 수 있다.

### 6.5 경로별 Cookie 전송 비교

| 요청 경로 | Path=/ (AAA) | Path=/abc (BBB) | 전송 개수 |
|---|---|---|---|
| / | O | X | 1 |
| /main | O | X | 1 |
| /abc | O | O | 2 |
| /abc/ | O | O | 2 |
| /abc/main | O | O | 2 |
| /abc/api/user | O | O | 2 |
| /abcd | O | X | 1 |
| /xyz/main | O | X | 1 |

※ Domain, Secure, SameSite 등 다른 Cookie 전송 조건은
  모두 충족하는 것을 전제로 한다.

### 6.6 동일 도메인 내 Cookie 전달 흐름도

```text
+-------------------------------------------------------------------+
|                      Browser Cookie Storage                       |
|                                                                   |
|   Name              Value              Path                       |
|   -------------------------------------------------------------   |
|   JSESSIONID         AAA                /                          |
|   JSESSIONID         BBB                /abc                       |
|                                                                   |
+-------------------------------------------------------------------+
                 |                               |
                 |                               |
                 v                               v

          GET /main 요청                 GET /abc/main 요청
                 |                               |
                 v                               v

+-------------------------------+  +-------------------------------+
| Request Cookie                |  | Request Cookie                |
|                               |  |                               |
| JSESSIONID=AAA                |  | JSESSIONID=BBB;               |
|                               |  | JSESSIONID=AAA                |
+-------------------------------+  +-------------------------------+
                 |                               |
                 v                               v
+-------------------------------+  +-------------------------------+
|        A 시스템 WAS           |  |        B 시스템 WAS           |
|                               |  |                               |
|          AAA 전달             |  |      AAA, BBB 동시 전달       |
+-------------------------------+  +-------------------------------+
                 |                               |
                 v                               v
+-------------------------------+  +-------------------------------+
| A 시스템 Session 조회         |  | B 시스템 Session 조회         |
|                               |  |                               |
| AAA를 기준으로 조회           |  | AAA 또는 BBB 중 어떤 값을     |
|                               |  | 채택하는지에 따라 결과 상이   |
+-------------------------------+  +-------------------------------+
```

A 시스템 요청 시에는 Path=/인 JSESSIONID만 전달된다.

반면 B 시스템 요청 시에는 Path=/ 및 Path=/abc인
JSESSIONID가 동시에 전달된다.

따라서 B 시스템 WAS에서 실제로 어떤 Session ID를
채택하는지가 핵심이다.

### 6.7 Cookie 전송 우선순위

RFC 6265 Section 5.4에서는 Cookie의 전송 순서를
다음과 같이 권고하고 있다.

1. Path 길이가 긴 Cookie를 먼저 배치한다.
2. Path 길이가 동일한 경우 먼저 생성된 Cookie를 앞에 배치한다.

따라서 아래와 같이 Cookie가 존재하는 경우

```text
JSESSIONID=AAA    Path=/
JSESSIONID=BBB    Path=/abc
JSESSIONID=CCC    Path=/abc/api
```

/abc/api/user 요청 시 일반적인 Cookie 전송 순서는 다음과 같다.

```http
Cookie: JSESSIONID=CCC; JSESSIONID=BBB; JSESSIONID=AAA
```

[전송 순서]

```text
1순위 : /abc/api
2순위 : /abc
3순위 : /
```

| Path | 전송 순서 | 비고 |
|---|---|---|
| /abc/api | 1 | 가장 구체적인 경로 |
| /abc | 2 | 상위 경로 |
| / | 3 | Root 경로 |

단, 이는 브라우저의 Cookie 헤더 배치 순서에 대한 권고이며,
Server에서 실제 사용할 Cookie를 결정하는 우선순위는 아니다.

또한 모든 브라우저가 해당 순서를 반드시 보장하는 것은 아니다.

### 6.8 WAS에서의 JSESSIONID 선택

Client가 Server에 Cookie를 전달하는 경우,
Cookie 요청 헤더에는 Path 정보가 포함되지 않는다.

[브라우저 저장 정보]

```text
JSESSIONID=AAA; Path=/
JSESSIONID=BBB; Path=/abc
```

[실제 HTTP Request]

```http
Cookie: JSESSIONID=BBB; JSESSIONID=AAA
```

따라서 WAS는 Cookie 요청 헤더만으로
각 JSESSIONID가 어떤 Path에서 발급된 것인지
직접 구분할 수 없다.

실제 JSESSIONID 선택 방식은 다음 요소에 따라 달라질 수 있다.

- WAS 제품 및 버전
- Cookie Parsing 방식
- Session ID 유효성 검사 방식
- 애플리케이션의 Cookie 처리 로직
- WEB Server 및 L7의 Cookie 처리 방식

Tomcat 9의 공개 소스코드인 CoyoteAdapter에서는
먼저 발견된 Session Cookie를 우선 후보로 사용하고,
해당 Session ID가 유효하지 않은 경우 뒤에 전달된
동일 명칭의 Session Cookie를 다시 검토하는 처리 방식이 확인된다.

단, 이를 모든 WAS의 공통 동작 방식으로 볼 수는 없다.

RFC 6265 Section 4.2.2에서도 Server가 동일 명칭의
Cookie 전송 순서에 의존하지 않도록 권고하고 있다.

따라서 Path=/인 Cookie가 항상 우선되거나
Path=/abc인 Cookie가 항상 최종 선택된다고
단정할 수 없다.

### 6.9 브라우저 전송 순서와 WAS 선택의 차이

```text
[ Browser ]

JSESSIONID=AAA (Path=/)
JSESSIONID=BBB (Path=/abc)

              |
              | /abc/main 요청
              |
              v

[ HTTP Request Header ]

Cookie: JSESSIONID=BBB; JSESSIONID=AAA

              |
              v

[ WAS Cookie Parsing ]

       +------+------+
       |             |
       v             v

   BBB 선택       AAA 선택
       |             |
       v             v

   B 시스템       A 시스템
   Session ID     Session ID
```

BBB가 B 시스템의 유효한 Session ID이고,
AAA가 A 시스템에서만 유효한 Session ID인 경우를 가정하면
아래와 같은 결과가 발생할 수 있다.

| 구분 | 결과 |
|---|---|
| BBB 선택 | B 시스템의 기존 Session 조회 가능 |
| AAA 선택 | B 시스템의 기존 Session 조회 실패 가능 |
| 유효한 Session 없음 | 애플리케이션에 따라 신규 Session 생성 가능 |

즉, Cookie가 어떤 순서로 전달되는지와
WAS가 실제 어떤 Session ID를 사용하는지는
별개의 개념으로 구분해야 한다.

---

## 7. 동일 명칭의 JSESSIONID 사용에 따른 문제점

### 7.1 Session 충돌 발생 가능성

동일 도메인에서 복수의 애플리케이션이
동일한 JSESSIONID 명칭을 사용하는 경우
하나의 HTTP 요청에 복수의 Session ID가 포함될 수 있다.

```text
[ Browser ]
     |
     | Cookie: JSESSIONID=BBB;
     |         JSESSIONID=AAA
     |
     v
[ L7 / Web Server ]
     |
     v
[ B 시스템 WAS ]
     |
     +-- BBB : B 시스템 Session ID
     |
     +-- AAA : A 시스템 Session ID
```

B 시스템에서 A 시스템의 Session ID를 선택하는 경우,
해당 Session ID에 대한 정보가 존재하지 않을 수 있다.

### 7.2 발생 가능한 현상

- 기존 Session 정보 조회 실패
- 로그인 상태 해제
- 신규 Session 반복 생성
- 특정 URL 접속 시 인증 오류 발생
- 반복적인 로그인 페이지 Redirect
- 시스템 간 Session 식별 오류
- WAS 부하분산 환경에서 Sticky Session 처리 오류

위 현상은 동일 명칭의 Cookie가 존재한다는 이유만으로
반드시 발생하는 것은 아니며, WAS 및 인증 처리 방식에 따라
발생 여부가 달라진다.

### 7.3 동일 Name / Domain / Path 사용 시 문제

A 시스템과 B 시스템에서 동일한 Name, Domain, Path를
비롯한 Cookie 저장 범위를 사용하는 경우
기존 Cookie가 새로운 값으로 교체될 수 있다.

[A 시스템 Response]

```http
Set-Cookie: JSESSIONID=AAA; Path=/
```

[B 시스템 Response]

```http
Set-Cookie: JSESSIONID=BBB; Path=/
```

[브라우저 내 Cookie 변경]

```text
+----------------------------------+
| 최초 A 시스템 접속               |
| JSESSIONID=AAA                   |
| Path=/                           |
+----------------------------------+
                 |
                 v
+----------------------------------+
| B 시스템 접속 및 Cookie 재발급   |
| JSESSIONID=BBB                   |
| Path=/                           |
+----------------------------------+
                 |
                 v
+----------------------------------+
| 기존 Cookie 값 변경              |
| AAA -> BBB                       |
+----------------------------------+
                 |
                 v
+----------------------------------+
| A 시스템 재접속                  |
| Cookie: JSESSIONID=BBB           |
+----------------------------------+
                 |
                 v
+----------------------------------+
| 기존 A 시스템 Session 조회       |
| 실패 가능                        |
+----------------------------------+
```

동일한 Cookie 저장 범위에서 새로운 값이 발급되면
기존 JSESSIONID 값이 변경될 수 있다.

이에 따라 기존 시스템의 Session을 정상적으로
조회하지 못하는 문제가 발생할 수 있다.

단, WAS가 기존 Session ID를 재사용하거나
별도의 세션 공유 구성을 사용하는 경우에는
실제 동작이 달라질 수 있다.

### 7.4 Cookie Path에 따른 문제 유형 비교

| 구분 | 동일 Path 사용 | 서로 다른 중첩 Path 사용 |
|---|---|---|
| A 시스템 Path | / | / |
| B 시스템 Path | / | /abc |
| Cookie 명칭 | 동일 | 동일 |
| 브라우저 저장 | 기존 값 교체 가능 | 별도 Cookie 저장 |
| 주요 문제 | 기존 Session ID 덮어쓰기 | 복수 Session ID 동시 전송 |
| 영향 | 기존 Session 조회 실패 가능 | Session ID 선택 오류 가능 |

### 7.5 WEB / WAS / L7 연계 환경에서의 고려사항

```text
                  [ Client / Browser ]
                           |
                           | Cookie
                           v
                        [ L7 ]
                           |
                           v
                 [ WEB / Reverse Proxy ]
                   Nginx / WebtoB 등
                           |
             +-------------+-------------+
             |                           |
             v                           v
        [ A 시스템 ]                [ B 시스템 ]
        Tomcat / JEUS               Tomcat / JEUS
        Context: /                  Context: /abc
```

실제 운영 환경에서는 브라우저와 WAS 사이에
L7, WEB Server, Reverse Proxy 등이 존재할 수 있다.

따라서 브라우저의 Cookie 전송 순서뿐만 아니라
중간 장비의 Cookie 재작성 여부 및 WAS의 Session ID
처리 방식까지 함께 고려해야 한다.

주요 영향 요소는 다음과 같다.

- L7의 Cookie 기반 부하분산 처리
- Reverse Proxy의 Cookie Domain 및 Path 변경
- HTTP Request의 Cookie Header 변경
- HTTP Response의 Set-Cookie Header 변경
- 외부 URL과 내부 WAS Context Path의 차이
- WAS의 동일 명칭 Session Cookie 처리 방식

---

## 8. JSESSIONID와 WAS 다중화 환경

### 8.1 WAS 다중화 구조

```text
                 [ Client ]
                      |
                 [ L4 / L7 ]
                      |
           +----------+----------+
           |                     |
        [ WAS 01 ]            [ WAS 02 ]
           |                     |
      Session ABC123        Session 없음
```

Client가 최초 WAS 01에 접속하여 Session을 생성한 이후,
후속 요청이 WAS 02로 전달되는 경우를 가정한다.

WAS 간 Session 공유가 구성되어 있지 않다면
WAS 02에서는 동일한 JSESSIONID가 전달되더라도
해당 Session 정보를 조회하지 못할 수 있다.

### 8.2 Sticky Session

동일 사용자의 요청을 기존 Session을 생성한
WAS로 지속적으로 전달하는 방식이다.

L7 또는 Load Balancer 설정에 따라
JSESSIONID, 별도 Persistence Cookie 등의 정보를 활용할 수 있다.

```text
                    [ Client ]
                         |
                         | JSESSIONID=ABC123
                         v
                     [ L7 / LB ]
                         |
             +-----------+-----------+
             |                       |
             v                       v
         [ WAS 01 ]              [ WAS 02 ]
         Session 존재            Session 없음
             ^
             |
       동일 사용자 요청 유지
```

Sticky Session은 동일 사용자의 요청을 동일한 WAS로
전달하는 방식이며, Session 데이터 자체를 복제하거나
공유하는 방식은 아니다.

따라서 WAS 재기동 또는 장애 발생 시
기존 Session이 유실될 수 있다.

### 8.3 Session Clustering

복수의 WAS 간 Session 정보를 복제 또는 공유하여,
요청이 다른 WAS로 전달되더라도 기존 Session을
유지할 수 있도록 구성하는 방식이다.

```text
                 [ Client ]
                      |
                 [ L4 / L7 ]
                      |
           +----------+----------+
           |                     |
        [ WAS 01 ]            [ WAS 02 ]
           |                     |
      Session ABC123        Session ABC123
           |                     |
           +<------------------->+
               Session 복제
```

### 8.4 외부 Session Storage

Redis 등 외부 저장소를 활용하여
복수의 WAS가 공통 Session 정보를 조회하는 방식이다.

```text
                  [ Client ]
                       |
                  [ L4 / L7 ]
                       |
            +----------+----------+
            |                     |
         [ WAS 01 ]            [ WAS 02 ]
            |                     |
            +----------+----------+
                       |
                [ Session Storage ]
                     Redis
                       |
                Session ABC123
```

동일한 JSESSIONID를 전달받는 것과
실제 Session 데이터를 공유하는 것은 별개의 개념이다.

### 8.5 Session 관리 방식 비교

| 구분 | Sticky Session | Session Clustering | 외부 Session Storage |
|---|---|---|---|
| 주요 방식 | 동일 WAS로 요청 전달 | WAS 간 Session 복제 또는 공유 | 외부 저장소 활용 |
| Session 저장 | 개별 WAS | 복수 WAS 또는 공유 저장소 | Redis 등 |
| WAS 간 이동 | 기존 Session 조회 실패 가능 | 복제 상태에 따라 유지 가능 | 공유 저장소를 통해 유지 가능 |
| WAS 재기동 | Session 유실 가능 | 다른 WAS를 통해 유지 가능 | 외부 저장소를 통해 유지 가능 |

---

## 9. Session 만료 및 Cookie 삭제

### 9.1 Session Timeout

Server에서 설정된 일정 시간 동안 Session에 대한
유효한 요청이 없는 경우 해당 Session이 만료될 수 있다.

브라우저에 JSESSIONID가 남아 있더라도
Server의 Session이 만료된 경우 기존 사용자 상태를
유지할 수 없다.

```text
[ Browser ]                      [ WAS ]

JSESSIONID=ABC123  -------------> Session ABC123
                                        |
                                        v
                                 Session Timeout
                                        |
                                        v
                                   Session 삭제

JSESSIONID=ABC123  -------------> Session 조회 실패
```

즉, 브라우저에 JSESSIONID가 존재한다고 해서
Server의 Session이 반드시 유효한 것은 아니다.

### 9.2 Session Cookie

Expires 및 Max-Age가 설정되지 않은 Cookie를
일반적으로 Session Cookie라고 한다.

Session Cookie는 일반적으로 브라우저 세션 종료 시
삭제되지만, 브라우저의 세션 복원 기능에 따라
다시 복원될 수도 있다.

따라서 브라우저 Cookie의 유지 기간과
Server의 Session Timeout은 별도로 관리된다.

### 9.3 Cookie 삭제

Server는 Max-Age=0 또는 과거 Expires 값을 설정하여
Client에게 Cookie 삭제를 요청할 수 있다.

```http
Set-Cookie: JSESSIONID=; Path=/; Max-Age=0
```

Path=/abc인 Cookie까지 삭제하기 위해서는
해당 Path에 대한 삭제 처리가 별도로 필요하다.

```http
Set-Cookie: JSESSIONID=; Path=/; Max-Age=0
Set-Cookie: JSESSIONID=; Path=/abc; Max-Age=0
```

[삭제 전]

| Name | Value | Path |
|---|---|---|
| JSESSIONID | AAA | / |
| JSESSIONID | BBB | /abc |

[Path=/인 Cookie만 삭제한 이후]

| Name | Value | Path |
|---|---|---|
| JSESSIONID | BBB | /abc |

Cookie 삭제 시 기존 Cookie의 Name, Domain, Path 등
저장 범위에 맞추어 삭제 처리를 수행해야 한다.

또한 로그아웃 시에는 Cookie 삭제와 별도로
Server 측 Session 무효화 처리가 필요하다.

---

## 10. 대응 및 개선 방안

### 10.1 시스템별 Cookie Name 분리

동일 도메인에서 서로 독립적인 시스템이 운영되는 경우
시스템별 Session Cookie 명칭을 분리하는 방안을 검토한다.

[변경 전]

```text
A 시스템 : JSESSIONID / Path=/
B 시스템 : JSESSIONID / Path=/abc
```

[HTTP Request]

```http
Cookie: JSESSIONID=BBB; JSESSIONID=AAA
```

[변경 후]

```text
A 시스템 : A_JSESSIONID / Path=/
B 시스템 : B_JSESSIONID / Path=/abc
```

[HTTP Request]

```http
Cookie: B_JSESSIONID=BBB; A_JSESSIONID=AAA
```

[개선 후 동작 구조]

```text
+-----------------------------------------------------------+
|                  Browser Cookie Storage                   |
|                                                           |
|   Name              Value              Path               |
|   -----------------------------------------------------   |
|   A_JSESSIONID       AAA                /                  |
|   B_JSESSIONID       BBB                /abc               |
+-----------------------------------------------------------+
              |                             |
              v                             v
        /main 요청                   /abc/main 요청
              |                             |
              v                             v
+--------------------------+  +-----------------------------+
| A_JSESSIONID=AAA         |  | B_JSESSIONID=BBB            |
|                          |  | A_JSESSIONID=AAA            |
+--------------------------+  +-----------------------------+
              |                             |
              v                             v
+--------------------------+  +-----------------------------+
| A 시스템 WAS             |  | B 시스템 WAS                |
|                          |  |                             |
| A_JSESSIONID 사용        |  | B_JSESSIONID 사용           |
+--------------------------+  +-----------------------------+
```

각 시스템에서 고유한 Session Cookie 명칭을 사용하면
복수의 Cookie가 동시에 전달되더라도
시스템별 Session ID를 명확하게 구분할 수 있다.

따라서 동일 명칭의 Session ID가 중복 전달되는 문제를
방지할 수 있다.

### 10.2 시스템별 Path 분리

가능한 경우 시스템별 Context Path와
Cookie Path를 일치하도록 구성한다.

```text
A 시스템 : Path=/system-a
B 시스템 : Path=/system-b
```

| 요청 경로 | A 시스템 Cookie | B 시스템 Cookie |
|---|---|---|
| /system-a/main | O | X |
| /system-b/main | X | O |

서로 중첩되지 않는 경로를 사용하여
불필요한 Cookie 전송을 최소화할 수 있다.

단, Root 경로인 /를 사용하는 시스템이 존재하는 경우
하위 경로에도 해당 Cookie가 전송되므로
Path 분리만으로 문제를 완전히 해결할 수 없다.

### 10.3 시스템별 Domain 분리

```text
A 시스템 : a.example.com
B 시스템 : b.example.com
```

Domain 분리 및 Host-Only Cookie 설정을 통해
시스템 간 Cookie 전송 범위를 분리할 수 있다.

단, Domain=example.com과 같이 공통 상위 도메인을
지정하는 경우 하위 도메인 간 Cookie가 전달될 수 있으므로
Domain 설정에 유의해야 한다.

### 10.4 Tomcat 설정 예시

[context.xml]

```xml
<Context
    sessionCookieName="ABC_JSESSIONID"
    sessionCookiePath="/abc">
</Context>
```

| 설정 항목 | 설명 |
|---|---|
| sessionCookieName | Session Cookie 명칭 지정 |
| sessionCookiePath | Session Cookie 전송 경로 지정 |
| sessionCookieDomain | Session Cookie 도메인 범위 지정 |

### 10.5 Spring Boot 설정 예시

[application.yml]

```yaml
server:
  servlet:
    session:
      cookie:
        name: ABC_JSESSIONID
        path: /abc
        http-only: true
        secure: true
        same-site: lax
      timeout: 30m
```

위 설정은 해당 속성을 지원하는 Spring Boot 버전의
내장 Servlet Container 사용 환경을 기준으로 한다.

외장 Tomcat, JEUS 또는 Spring Session을 사용하는 경우
실제 설정 적용 위치 및 우선순위가 달라질 수 있다.

### 10.6 WEB / WAS / L7 설정 고려사항

- WAS별 Session Cookie Name 분리
- WAS별 Session Cookie Path 및 Domain 설정
- Nginx 등 Reverse Proxy의 Cookie 재작성 설정
- L7의 Cookie 기반 Sticky Session 설정
- 외부 요청 URL과 내부 Context Path 일치 여부
- Session Clustering 및 외부 Session Storage 구성
- 기존 브라우저에 저장된 중복 Cookie 삭제 방안

Session Cookie 명칭을 변경하는 경우에는
기존 로그인 세션, SSO 및 Sticky Session에 미치는
영향을 사전에 검토해야 한다.

### 10.7 개선 방안 비교

| 개선 방안 | 주요 효과 | 고려사항 |
|---|---|---|
| Cookie Name 분리 | 동일 명칭 Cookie 충돌 방지 | WAS 및 L7 설정 변경 필요 가능 |
| Cookie Path 분리 | 불필요한 Cookie 전송 방지 | Root 경로와 중첩되는 경우 한계 존재 |
| Domain 분리 | 시스템별 Cookie 전송 범위 분리 | 도메인 및 인증서 구성 고려 |
| Session 공유 | WAS 간 Session 유지 | 독립 시스템 간 Cookie 충돌의 직접적인 해결책은 아님 |

동일 도메인에서 Root 경로와 하위 경로를 사용하는
독립적인 시스템이 존재하는 경우
Session Cookie Name을 분리하는 것이 효과적인 개선 방안이다.

---

## 11. 최종 조사 결과

1. Cookie는 Client와 Server 간 상태 정보를 유지하기 위한
   데이터 저장 및 전달 수단이다.

2. JSESSIONID는 Java 기반 웹 애플리케이션의
   HTTP Session을 식별하기 위한 기본 Cookie 명칭이다.

3. Server는 Set-Cookie 응답 헤더를 통해 Cookie를 발급하며,
   Client는 Cookie 요청 헤더를 통해 저장된 값을 전달한다.

4. 동일한 Domain 내에서도 Cookie Path가 서로 다른 경우
   동일 명칭의 Cookie가 복수로 존재할 수 있다.

5. Path=/인 Cookie는 동일 호스트의 모든 하위 경로에도
   전달될 수 있다.

6. Path=/와 Path=/abc인 JSESSIONID가 존재하는 경우
   /abc 하위 경로 요청 시 두 Cookie가 모두 전달될 수 있다.

7. RFC 6265에서는 Path 길이가 긴 Cookie를 먼저 전송하도록
   권고하고 있으나, 실제 WAS의 Session ID 선택 순서를
   보장하지는 않는다.

8. Cookie 요청 헤더에는 Path 정보가 포함되지 않으므로,
   Server는 Cookie 헤더만으로 동일 명칭의 Cookie가
   발급된 경로를 직접 구분할 수 없다.

9. 브라우저의 Cookie 전송 순서와 WAS의 Session ID 선택
   우선순위는 서로 다른 개념으로 구분해야 한다.

10. WEB Server, Reverse Proxy 및 L7이 연계된 환경에서는
    중간 장비의 Cookie 재작성 여부 및 Session 처리 방식까지
    함께 고려해야 한다.

11. 독립적인 복수의 시스템을 동일 Domain에서 운영하는 경우
    시스템별 Session Cookie Name 및 Path를 분리하여
    Session 충돌 가능성을 최소화하는 것이 권장된다.

### 핵심 요약

```text
[ 동일 Domain / 서로 다른 Path ]

JSESSIONID=AAA; Path=/
JSESSIONID=BBB; Path=/abc

                  |
                  v

           /abc/main 요청

                  |
                  v

Cookie: JSESSIONID=BBB; JSESSIONID=AAA

                  |
                  v

동일 명칭의 JSESSIONID 동시 전달

                  |
                  v

WAS의 Session ID 선택 방식에 따라
Session 조회 결과가 달라질 수 있음

                  |
                  v

시스템별 Session Cookie Name 분리를 통한
Session 충돌 가능성 최소화
```

결론적으로 Path=/인 Cookie가 항상 우선되는 것은 아니며,
브라우저는 일반적으로 더 구체적인 Path의 Cookie를 먼저 전송한다.

다만 실제 운영 환경에서는 Cookie 전송 순서에 의존하기보다
시스템별 Session Cookie 명칭을 분리하여
Session 식별의 명확성과 서비스 안정성을 확보하는 것이 바람직하다.
