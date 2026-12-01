<div align="center">

<img src="frontend/public/homepage_logo.png" alt="잇담 로고" width="180" />

# 잇담 — 한 문장씩 이어 쓰는 공동 창작 게임

<strong>오늘의 단어에서 시작해 한 권의 책으로</strong><br/>여러 사용자가 쓴 문장을 이어 하나의 이야기를 완성하는 웹 서비스

![React](https://img.shields.io/static/v1?label=React&message=19&color=087EA4&style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/static/v1?label=TypeScript&message=6&color=3178C6&style=flat-square&logo=typescript&logoColor=white)
![Spring Boot](https://img.shields.io/static/v1?label=Spring%20Boot&message=4&color=6DB33F&style=flat-square&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/static/v1?label=FastAPI&message=AI&color=009688&style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/static/v1?label=PostgreSQL&message=DB&color=4169E1&style=flat-square&logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/static/v1?label=RabbitMQ&message=Queue&color=FF6600&style=flat-square&logo=rabbitmq&logoColor=white)

[개인 포트폴리오에서 프로젝트 보기](https://jj-yurim.github.io/Portfolio/#projects)

</div>

---

## 왜 만들었나

공동 창작을 시작하는 부담을 줄이기 위해 한 권의 책 대신 오늘의 단어와 한 문장을 출발점으로 삼았습니다. 다른 사용자의 문장에 자신의 한 문장을 더하고, AI 피드백을 참고해 다듬으면서 이야기의 다음 부분을 이어갑니다.

| 구분 | 내용 |
| --- | --- |
| 서비스 유형 | 일일 단어와 문장을 활용한 공동 창작 게임 |
| 사용자 흐름 | 오늘의 단어 확인 → 문장 작성 → AI 평가 확인 → 이야기 이어 쓰기 |
| 구성 | React SPA · Spring Boot API · FastAPI AI 서비스 |

---

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, TanStack Query |
| Backend | Java 21, Spring Boot 4, Flyway |
| AI 서비스 | Python, FastAPI, 외부 LLM |
| 인프라 | PostgreSQL, Redis, RabbitMQ, Docker Compose |

---

## 핵심 기능

- **오늘의 단어와 문장 작성** · 제시된 단어를 활용해 문장을 쓰고 제출합니다.
- **AI 문장 평가** · 작성한 문장을 비동기로 평가하고 결과를 화면에서 확인합니다.
- **이야기 이어 쓰기와 책** · 다른 사용자의 문장을 바탕으로 이야기를 이어 작성하고 완성된 책을 열어 봅니다.

### 이용 흐름

1. 오늘의 단어를 확인하고 문장을 작성합니다. 초안을 저장하거나 불러와 이어 쓸 수 있습니다.
2. 평가를 보내면 서버가 문장 버전별로 요청을 처리합니다. 사용자는 평가 화면에서 진행 상태와 결과를 확인합니다.
3. 평가 후 문장을 다시 다듬거나 다른 문장을 작성할 수 있습니다. 완성된 책은 라이브러리에서 목록과 상세 내용을 확인할 수 있습니다.

| 화면·기능 | 확인할 코드 |
| --- | --- |
| 초안 저장과 이어 쓰기 | [문장 편집기](frontend/src/features/sentences/components/SentenceDraftEditor.tsx) |
| 요청 상태와 평가 결과 | [평가 패널](frontend/src/features/sentences/components/SentenceEvaluationPanel.tsx) · [결과 화면](frontend/src/features/sentences/components/SentenceEvaluationResult.tsx) |
| 문장 평가와 책 생성 연동 | [AI 서비스 라우트](ai-service/app/api/routes.py) · [평가 메시지 처리](ai-service/app/evaluation_mq.py) |
| 책 조회 | [라이브러리 API](backend/src/main/java/com/ssafy/c206/backend/book/api/LibraryController.java) |

### 주요 API

| 요청 | 동작 |
| --- | --- |
| `POST /api/v1/sentences` | 새 문장의 초안 생성 |
| `POST /api/v1/sentence-versions/{versionId}/evaluations` | 특정 문장 버전 평가 요청 |
| `GET /api/v1/sentence-versions/{versionId}/evaluation` | 문장 버전별 평가 조회 |
| `GET /api/v1/evaluation-usage/today` | 오늘의 평가 사용량 조회 |
| `GET /api/v1/library/books` | 라이브러리 책 목록 조회 |

---

## 담당 역할

**정유림 · 팀장 · 프런트엔드**

팀을 이끌며 문장 작성과 AI 평가 화면을 개발했습니다. 평가 대기 중에도 사용자가 다음 문장을 이어 쓸 수 있도록 입력 상태와 평가 상태를 관리했습니다.

| 구분 | 내용 |
| --- | --- |
| 문제 | 이전 문장의 AI 평가가 늦게 도착하면, 기다리는 동안 새로 쓴 문장이 결과 처리 과정에서 덮일 수 있었습니다. |
| 처리 | 평가를 요청한 문장과 편집기의 현재 입력을 구분해, 이전 평가가 도착해도 이후 입력을 유지합니다. |
| 확인할 코드 | [문장 편집기](frontend/src/features/sentences/components/SentenceDraftEditor.tsx) · [문장 평가 패널](frontend/src/features/sentences/components/SentenceEvaluationPanel.tsx) |

### 대표 구현 · 비동기 평가 중 새 문장 보존

1. 평가를 보내기 전에 저장되지 않은 글을 초안으로 저장합니다. 평가에 사용할 버전 ID와 당시 문장 내용을 요청 시점에 따로 기록합니다.
2. 요청이 성공하면 평가 결과를 해당 버전으로 조회하도록 설정하고, 편집기를 이전 버전에서 분리합니다. 이때 URL의 `versionId`도 제거해 새로고침으로 이미 평가를 보낸 버전이 편집기에 다시 붙는 일을 막습니다.
3. 사용자의 최신 입력과 제출한 내용을 비교합니다. 같은 글이 남아 있으면 편집기를 비우고, 이미 다른 내용을 입력했다면 그 문장을 유지합니다.
4. 평가 요청에 실패하면 편집기 분리를 실행하지 않습니다. 사용자가 작성한 내용이 화면에 남아 다시 제출할 수 있습니다.

| 확인 상황 | 예상 동작 |
| --- | --- |
| 제출 후 바로 다음 문장 작성 | 이전 평가 상태가 바뀌어도 다음 문장이 유지됩니다. |
| 제출 이후 내용을 편집하지 않음 | 성공 후 편집기가 비워져 새 문장을 쓸 수 있습니다. |
| 평가 요청 실패 | 초안과 현재 입력을 유지합니다. |

---

## 시스템 흐름

```mermaid
flowchart LR
  A["React 문장 편집기"] --> B["Spring Boot 평가 요청"]
  B --> C["RabbitMQ"]
  C --> D["FastAPI AI 평가"]
  D --> C
  C --> B
  B --> E["평가 결과 갱신"]
  A --> F["사용자의 현재 입력 유지"]
```

### 폴더 구조

```
frontend/      창작·평가·책 화면
backend/       API와 Flyway DB 마이그레이션
ai-service/    문장 평가·책 생성 AI 서비스
infra/         로컬 데이터베이스·메시지 큐 설정
```

---

## 실행 방법

Docker Compose, Java 21, Python 3.12, Node.js 24.18.0, pnpm 11.17.0을 사용합니다.

**로컬 인프라** [환경 변수 예시](infra/.env.example)를 `infra/.env`로 복사해 로컬 DB와 큐에 사용할 값을 넣습니다. 저장소 루트에서 실행합니다.

```bash
docker compose --env-file infra/.env -f infra/compose.yml up -d
```

**백엔드와 AI 서비스** 백엔드 환경 변수는 [Spring 설정](backend/src/main/resources/application.properties)을 참고해 로컬 인프라와 맞춥니다. `backend/`에서 `./gradlew bootRun`을 실행합니다. Windows에서는 `.\gradlew.bat bootRun`을 사용합니다. AI 평가는 [AI 서비스 안내](ai-service/README.md)와 [환경 변수 예시](ai-service/.env.example)를 따라 별도 터미널에서 실행합니다.

**프런트엔드** [환경 변수 예시](frontend/.env.example)를 참고합니다. 화면을 먼저 살펴보려면 `VITE_ENABLE_MSW=true`로 설정합니다.

```bash
cd frontend
corepack pnpm install --frozen-lockfile
corepack pnpm dev
```

프런트엔드는 기본 `http://localhost:5173`에서 열립니다. 원본 DB 덤프 없이 Flyway 마이그레이션으로 로컬 DB를 준비합니다.

### 로컬에서 확인할 순서

- `VITE_ENABLE_MSW=true`로 실행하면 로컬 백엔드와 AI 키 없이 모의 응답으로 문장 작성과 평가 UI를 살펴볼 수 있습니다.
- 서비스 연동은 PostgreSQL·Redis·RabbitMQ와 AI 서비스를 시작한 후 진행합니다. 평가 요청, 평가 결과 조회, 결과 수신 중 입력 보존을 순서대로 확인합니다.
- 프런트엔드에서 `corepack pnpm test`로 테스트를 실행할 수 있습니다. 문장 버전 API의 응답 처리는 [API 테스트](frontend/src/features/sentences/api.test.ts)에서 확인합니다.
