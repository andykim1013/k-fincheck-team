# K-FinCheck 팀 협업 기록

국내 주식의 시세, 공시 실적, 투자의견을 한 화면에서 보고, 조회한 자료를 근거로 AI에게 질문하는 웹 서비스입니다.

> **팀 원본 [JongSeoIm/k-fincheck](https://github.com/JongSeoIm/k-fincheck)의 포크입니다.** 4인 팀이 함께 만든 통합본과 커밋 기록을 그대로 담았습니다. 팀 전체 코드를 제가 작성한 것은 아닙니다.
> 제가 개인 브랜치에서 구현한 버전은 [andykim1013/K-FinCheck](https://github.com/andykim1013/K-FinCheck)에 따로 정리했습니다.
> 학습용 프로젝트이며 투자 권유가 아닙니다.

![메인 화면 설계서](docs/screens/K-FinCheck_화면설계서_메인.png)

## 기간·팀

- 2026.10 ~ 2026.11, 4인 팀 (한경닷컴 IT교육센터 과정)

## 담당 역할과 기여

| 구분 | 내용 |
| --- | --- |
| 역할 | PM. 요구사항·API 명세, AI 답변 정책 |
| 개인 브랜치 구현 | 시세·차트 화면, 회원, 공시 실적 저장, FastAPI AI 서버와 챗봇, Kafka 연동 |
| 팀 통합본(`main`) | 코드 통합은 팀원이 수행. `main`에 남은 제 커밋은 [PR #2](https://github.com/JongSeoIm/k-fincheck/pull/2) 병합 1개 |

### 내 커밋 보기

[`dev/andykim1013`](https://github.com/andykim1013/k-fincheck-team/commits/dev/andykim1013) 브랜치에 작성자 `andy`로 된 커밋이 14개 있습니다.

| 날짜 | 커밋 | 내용 |
| --- | --- | --- |
| 11-02 | [`24aee41`](https://github.com/andykim1013/k-fincheck-team/commit/24aee41) | 1차 개발: KIS 시세 연동, 차트, 투자의견 |
| 11-05 | [`98ed590`](https://github.com/andykim1013/k-fincheck-team/commit/98ed590) | 회원가입·로그인, 계정별 관심 종목 |
| 11-05 | [`dbd6640`](https://github.com/andykim1013/k-fincheck-team/commit/dbd6640) | OpenDART 기업·실적 저장 |
| 11-05 | [`342ce3a`](https://github.com/andykim1013/k-fincheck-team/commit/342ce3a) | AI 서버와 금융 챗봇 연결 |
| 11-06 | [`ff93d8f`](https://github.com/andykim1013/k-fincheck-team/commit/ff93d8f) | 3차 개발: Kafka 발행·소비, 전 주기 차트, 질문 해석 |
| 11-18 | [`2c0c720`](https://github.com/andykim1013/k-fincheck-team/commit/2c0c720) | 화면 디자인 개선 |

11월 16일과 18일 커밋에는 **팀원이 만든 코드가 함께 들어 있습니다.** 18일 커밋은 팀원 브랜치(`dev/JongSeoIm`)의 기능 코드에 제 화면 디자인을 더한 것입니다. 제 구현만 보려면 11월 6일 커밋까지 보세요.

## 주요 기능 (팀 통합본)

- **실시간 시세**: KIS 체결을 Kafka로 전달하고 WebSocket으로 화면에 표시
- **차트**: 초봉부터 연봉까지 선·캔들 차트
- **기업 정보**: 연간 실적, 공시, 배당, 기업 일정, 증권사 투자의견
- **산업·정책 동향**: 공식 보도자료 수집과 종목별 관련도 판정
- **AI 질문**: 질문을 분류해 시세·실적·공시·사업보고서를 조회한 뒤 답변
- **회원**: 로그인, 계정별 관심 종목과 대화 기록

## 기술 스택

| 구분 | 사용 |
| --- | --- |
| 백엔드 | Java 21, Spring Boot 3.4.3, Spring Security, MyBatis 3.0.5, WebSocket, Spring Kafka |
| AI 서버 | Python, FastAPI, OpenAI API |
| 프론트엔드 | Next.js 16, React 19, Tailwind CSS 4, Recharts, Zustand |
| 데이터 | MariaDB, Kafka 3.9.2 |
| 외부 API | KIS Open API, OpenDART |

## 시스템 아키텍처

![시스템 아키텍처](docs/architecture/System_Architecture.png)

## 디렉터리 구조

```text
backend/           Spring Boot API, 시세 수신, 인증, 대화 저장
ai_server/         질문 분류, 자료 조회, 답변 생성
stock_dashboard/   Next.js 화면
database/          DB 변경 스크립트
docs/              설계서, ERD, 플로우차트, 개발 기록
compose.yml        Kafka 실행 설정
```

## 문서

- [실시간 시세 실행 가이드](docs/실시간_시세_실행_가이드.md)
- [MariaDB 연결 가이드](docs/MariaDB_연결_가이드.md)
- [회원가입·로그인 연결 가이드](docs/회원가입_로그인_연결_가이드.md)
- [개발 진행 및 수정 기록](docs/개발_진행_및_수정_기록.md)

API 키와 DB 비밀번호는 저장소에 없습니다. `ai_server/.env.example`과 위 가이드를 보고 직접 설정해야 합니다.

## 브랜치

| 브랜치 | 내용 |
| --- | --- |
| `main` | 팀 통합본 (기본 브랜치) |
| `dev/andykim1013` | 제 작업 브랜치 |

팀원 작업 브랜치는 [팀 원본](https://github.com/JongSeoIm/k-fincheck/branches)에서 볼 수 있습니다. 이 포크에서 바꾼 것은 `main`의 README뿐입니다.
