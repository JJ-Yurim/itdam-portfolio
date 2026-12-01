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

---

## 담당 역할

**정유림 · 팀장 · 프런트엔드**

팀을 이끌며 문장 작성과 AI 평가 화면을 개발했습니다. 평가 대기 중에도 사용자가 다음 문장을 이어 쓸 수 있도록 입력 상태와 평가 상태를 관리했습니다.

| 구분 | 내용 |
| --- | --- |
| 문제 | 이전 문장의 AI 평가가 늦게 도착하면, 기다리는 동안 새로 쓴 문장이 결과 처리 과정에서 덮일 수 있었습니다. |
| 처리 | 평가를 요청한 문장과 편집기의 현재 입력을 구분해, 이전 평가가 도착해도 이후 입력을 유지합니다. |
| 확인할 코드 | [문장 편집기](frontend/src/features/sentences/components/SentenceDraftEditor.tsx) · [문장 평가 패널](frontend/src/features/sentences/components/SentenceEvaluationPanel.tsx) |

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
