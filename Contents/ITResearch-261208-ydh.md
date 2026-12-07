# `package.json`과 `package-lock.json` 간단 정리

## 1. package.json이란?

`package.json`은 Node.js 프로젝트의 기본 설정과 패키지 정보를 관리하는 파일입니다.

### 주요 역할
- 프로젝트 이름, 버전, 설명 등 기본 정보 관리
- 프로젝트에서 사용하는 라이브러리(패키지) 목록 관리
- `npm run`으로 실행할 명령어 정의
- 프로젝트 실행 및 개발에 필요한 패키지 구분

### 주요 항목

| 항목 | 설명 |
|---|---|
| `name` | 프로젝트 이름 |
| `version` | 프로젝트 버전 |
| `scripts` | 실행할 명령어 정의 |
| `dependencies` | 실제 애플리케이션 실행에 필요한 패키지 |
| `devDependencies` | 개발, 테스트, 빌드 과정에 필요한 패키지 |

### 예시

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "scripts": {
    "start": "node index.js",
    "test": "jest"
  },
  "dependencies": {
    "express": "^4.18.0"
  },
  "devDependencies": {
    "jest": "^29.0.0"
  }
}
```

---

## 2. package-lock.json이란?

`package-lock.json`은 실제로 설치된 패키지들의 정확한 버전과 의존성 정보를 기록하는 파일입니다.

### 주요 역할
- 설치된 패키지의 정확한 버전 고정
- 패키지 간 의존 관계 기록
- 개발자마다 다른 패키지 버전이 설치되는 문제 최소화
- 동일한 환경에서 일관된 패키지 설치 지원

`package.json`에서 패키지 버전을 범위로 지정하더라도 `package-lock.json`에는 실제 선택된 구체적인 버전이 기록됩니다.

---

## 3. 두 파일의 차이점

| 구분 | package.json | package-lock.json |
|---|---|---|
| 목적 | 프로젝트 설정 및 패키지 선언 | 설치된 패키지 정보 기록 |
| 버전 정보 | 허용 버전 범위 지정 가능 | 실제 설치된 정확한 버전 기록 |
| 관리 방식 | 개발자가 직접 수정하는 경우가 많음 | npm이 자동 생성 및 갱신 |
| 주요 역할 | 어떤 패키지가 필요한지 정의 | 어떤 버전으로 설치할지 기록 |

---

## 4. 두 파일을 함께 사용하는 이유

예를 들어 여러 개발자가 하나의 프로젝트를 진행한다고 가정해 보겠습니다.

- `package.json`만 사용하는 경우 버전 범위에 따라 서로 다른 패키지 버전이 설치될 수 있습니다.
- `package-lock.json`까지 함께 사용하면 기록된 의존성 정보를 기준으로 설치할 수 있습니다.

따라서 개발자마다 다른 패키지 버전이 설치되는 문제를 줄이고, 프로젝트 환경을 일관되게 유지할 수 있습니다.

### 관련 npm 명령어

**1) npm install**

```bash
npm install
```

- package.json을 기준으로 패키지 설치
- package-lock.json이 존재하면 잠금 정보를 활용
- 패키지 변경 시 package-lock.json도 갱신될 수 있음

**2) npm ci**

```bash
npm ci
```

- package-lock.json에 기록된 의존성 기준으로 설치
- 기존 node_modules 삭제 후 새롭게 설치
- package.json과 package-lock.json의 내용이 일치해야 함
- CI/CD 및 배포 환경에서 주로 사용

---

## 5. 실무에서 기억할 점

1. `package.json`과 `package-lock.json`은 일반적으로 Git 저장소에 함께 커밋합니다.
2. 패키지를 추가하거나 버전을 변경할 때는 npm 명령어를 사용해 잠금 파일도 함께 갱신합니다.
3. `package-lock.json`은 특별한 이유가 없다면 직접 수정하지 않는 것이 좋습니다.
4. 팀 프로젝트나 배포 환경에서는 `npm ci`를 활용하면 일관된 설치 환경을 유지하는 데 도움이 됩니다.

---

## 6. 핵심 요약

- **package.json**: 프로젝트에 필요한 패키지와 실행 명령어를 정의하는 파일
- **package-lock.json**: 실제 설치된 패키지 버전과 의존성 구성을 기록하는 파일

### 한 줄 정리

`package.json`은 무엇을 설치할지 정의하고, `package-lock.json`은 실제로 어떤 버전이 설치되는지 기록하여 동일한 개발 환경을 유지하도록 도와줍니다.