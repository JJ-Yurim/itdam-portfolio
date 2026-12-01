# 잇담

## 프로젝트 소개

오늘의 단어로 쓴 문장을 여러 사용자가 이어 붙여 한 권의 책을 완성하는 공동 창작 게임입니다.

## 담당 역할

정유림 · 팀장 및 프런트엔드

- 팀장으로 프로젝트를 진행하고 문장 작성과 평가 화면을 개발했습니다.
- AI 평가 결과가 늦게 도착해도 사용자가 그사이에 새로 작성한 문장이 남도록 입력 상태를 관리했습니다.

[포트폴리오에서 프로젝트 보기](https://jj-yurim.github.io/Portfolio/#projects)

## 코드 구성과 로컬 실행

- [backend](backend)는 Spring Boot API와 Flyway 마이그레이션, [frontend](frontend)는 React 앱, [ai-service](ai-service)는 FastAPI 기반 AI 서비스입니다.
- 로컬 인프라 설정은 [infra](infra)의 환경 변수 예시를 참고하세요. 프런트엔드와 AI 서비스의 실행 명령은 각 폴더 README에 있습니다.
- DB는 마이그레이션으로 준비합니다. AI 평가와 소셜 로그인은 사용할 서비스의 자격 증명을 로컬 환경에 설정해야 합니다.
