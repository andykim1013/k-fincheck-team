<h1 align="center">K-FinCheck</h1>

<p align="center">조회한 근거로 답하는 주식 정보 서비스</p>

<img src="docs/readme/banner.png" width="100%" alt="K-FinCheck: 조회한 근거로 답하는 주식 정보 서비스">

<p align="center">
<img src="docs/readme/tech/java.svg" alt="Java">
<img src="docs/readme/tech/spring-boot.svg" alt="Spring Boot">
<img src="docs/readme/tech/spring-security.svg" alt="Spring Security">
<img src="docs/readme/tech/mybatis.svg" alt="MyBatis">
<img src="docs/readme/tech/kafka.svg" alt="Kafka">
<img src="docs/readme/tech/mariadb.svg" alt="MariaDB">
<img src="docs/readme/tech/python.svg" alt="Python">
<img src="docs/readme/tech/fastapi.svg" alt="FastAPI">
<img src="docs/readme/tech/openai-api.svg" alt="OpenAI API">
<img src="docs/readme/tech/nextjs.svg" alt="Next.js">
<img src="docs/readme/tech/react.svg" alt="React">
</p>

> [!NOTE]
> 팀 저장소 [JongSeoIm/k-fincheck](https://github.com/JongSeoIm/k-fincheck)의 포크입니다. 코드는 4명이 함께 만들었고, 제가 한 일은 [내가 한 일](#내가-한-일)에 따로 적었습니다. 학습용 프로젝트이며 투자 권유가 아닙니다.

## 한눈에 보기

<table>
<tr><th width="100" align="left">개요</th><td width="800">국내 주식의 실시간 시세와 공시 실적을 한 화면에서 보고, 조회한 자료를 근거로 AI에게 질문하는 웹 서비스입니다</td></tr>
<tr><th width="100" align="left">기간</th><td width="800">2026.10 ~ 2026.11</td></tr>
<tr><th width="100" align="left">팀</th><td width="800">한경닷컴 IT교육센터 4조, 4명</td></tr>
<tr><th width="100" align="left">내 역할</th><td width="800">PM. 요구사항·API 명세, AI 답변 정책, AI 서버, 차트·목표주가 화면</td></tr>
<tr><th width="100" align="left">결과</th><td width="800">AI 내부 평가 15문항 정답 <b>7개 → 13개</b>, 통합 테스트 211건 중 <b>205건 통과</b></td></tr>
</table>

<p align="center">
<a href="#1-왜-만들었나">왜 만들었나</a> ·
<a href="#2-무엇을-하나">무엇을 하나</a> ·
<a href="#3-어떻게-만들었나">어떻게 만들었나</a> ·
<a href="#4-무엇을-얻었나">무엇을 얻었나</a> ·
<a href="#실행-방법">실행 방법</a>
</p>

## 1. 왜 만들었나

종목 하나를 알아보려면 시세, 재무, 공시를 여러 서비스에서 따로 찾아야 합니다. 사업보고서는 길고 어려워 처음 보는 사람이 읽기 힘듭니다.

AI에게 물으면 편하지만 **숫자를 그럴듯하게 지어낼 수 있습니다.** 돈이 걸린 정보에서는 그냥 넘길 수 없는 문제입니다.

**목표**

- 시세, 차트, 실적, 공시를 한 화면에 모은다
- AI는 직접 조회한 자료로만 답한다
- 모든 답변에 출처와 기준 시점을 붙인다

## 2. 무엇을 하나

| 기능 | 설명 |
|---|---|
| 실시간 시세 | 체결 정보를 새로고침 없이 화면에 반영 |
| 차트 | 선·캔들 차트, 이동평균, 거래량 |
| 기업 정보 | 실적, 공시, 배당, 기업 일정 |
| 증권사 의견 | 목표주가 그래프와 투자의견 분포 |
| AI 질문 | 질문에 맞는 자료를 찾아 출처와 함께 답변 |
| 회원 | 로그인, 관심 종목, 이전 대화 보기 |

| 국내 주식 목록 | 종목 상세와 차트 |
|:---:|:---:|
| <img src="docs/readme/main.png" width="430" alt="국내 주식 목록과 등락 요약 화면"> | <img src="docs/readme/detail.png" width="430" alt="종목 시세와 캔들 차트 화면"> |
| **AI 답변과 출처** | **증권사 목표주가** |
| <img src="docs/readme/ai.png" width="330" alt="실적 질문에 출처와 함께 답하는 AI 화면"> | <img src="docs/readme/target.png" width="430" alt="목표주가 그래프와 투자의견 분포 화면"> |

## 3. 어떻게 만들었나

### 시스템 구조

![화면, 서버, 메시지와 DB, AI 서버, 외부 API로 나눈 구조](docs/readme/flow.png)

| 흐름 | 지나가는 길 |
|---|---|
| 시세 | KIS → 파일 Outbox → Kafka → Spring → WebSocket → 화면 |
| 조회 | 화면 → Spring → KIS·OpenDART·MariaDB |
| AI | 화면 → Spring → FastAPI → 자료 조회 → OpenAI → 출처와 함께 답변 |

시세는 Kafka로 보내기 전에 파일에 먼저 적습니다. Kafka가 잠시 멈춰도 **못 보낸 체결부터 순서대로 다시 보낼 수 있습니다.** 이 시세 파이프라인은 팀원이 구현했습니다.

### AI가 답하는 과정

```mermaid
flowchart TD
    Q[질문] --> I[종목 · 날짜 · 의도 해석]
    I -->|금융과 무관하거나 조건 부족| N[AI 호출 없이 안내]
    I --> T[시세 · 실적 · 공시 조회<br/>사업보고서 검색]
    T -->|조회 실패| E[자료 없음 · 일시 장애 안내]
    T --> L[OpenAI 답변 생성]
    L --> C{답변의 숫자가<br/>조회 자료에 있나?}
    C -->|있음| A[출처 · 기준 시점과 함께 표시]
    C -->|없음| R[한 번 다시 생성]
    R --> C2{다시 확인}
    C2 -->|있음| A
    C2 -->|없음| H[답변을 표시하지 않음]
```

### 가장 크게 고민한 문제: AI가 믿을 근거

<table>
<tr><th width="100" align="left">문제</th><td width="800">처음에는 네이버 검색 결과를 근거로 쓰려 했지만, 약관에서 AI 입력을 금지하고 있었습니다</td></tr>
<tr><th width="100" align="left">판단</th><td width="800">쓸 수 있는 자료이면서 원문을 확인할 수 있어야 했습니다</td></tr>
<tr><th width="100" align="left">해결</th><td width="800">근거를 KIS 시세, OpenDART 공시, 사업보고서, 정책 문서로 바꾸고 숫자 검사를 넣었습니다</td></tr>
<tr><th width="100" align="left">결과</th><td width="800">내부 평가 15문항에서 정답이 <b>7개에서 13개</b>로 늘었습니다</td></tr>
</table>

### 내가 한 일

| 구분 | 내용 |
|---|---|
| 기획 | 요구사항, API 명세, AI 답변 정책 |
| AI 서버 | FastAPI와 OpenAI 연동, 질문 해석, 자료 조회, 숫자 검사 |
| 백엔드 | AI 질문 API, 대화 저장, 회원가입·로그인, 공시 실적 저장 |
| 화면 | 차트, 증권사 목표주가와 투자의견 |

개인 브랜치 [`dev/andykim1013`](https://github.com/andykim1013/k-fincheck-team/commits/dev/andykim1013)에서 작업했고, 최종 통합은 팀원이 맡았습니다.

<details>
<summary><b>커밋으로 확인하기</b></summary>

| 날짜 | 커밋 | 내용 |
|---|---|---|
| 11-02 | [`24aee41`](https://github.com/andykim1013/k-fincheck-team/commit/24aee41) | KIS 시세 연동, 차트, 투자의견 |
| 11-05 | [`98ed590`](https://github.com/andykim1013/k-fincheck-team/commit/98ed590) | 회원가입·로그인, 계정별 관심 종목 |
| 11-05 | [`dbd6640`](https://github.com/andykim1013/k-fincheck-team/commit/dbd6640) | OpenDART 기업·실적 저장 |
| 11-05 | [`342ce3a`](https://github.com/andykim1013/k-fincheck-team/commit/342ce3a) | AI 서버와 챗봇 연결 |
| 11-06 | [`ff93d8f`](https://github.com/andykim1013/k-fincheck-team/commit/ff93d8f) | Kafka 발행·소비, 전 주기 차트, 질문 해석 |

작성자 `andy`로 된 커밋이 14개입니다. 11월 16일과 18일 커밋에는 팀원 코드가 섞여 있으니, 제 구현만 보려면 11월 6일까지 보세요.

</details>

<details>
<summary><b>대화 API에서 신경 쓴 점 (개인 브랜치)</b></summary>

- 대화방을 찾을 때 회원 ID와 대화방 ID를 함께 조건에 넣어 **다른 회원의 대화를 볼 수 없게** 했습니다.
- AI가 정상적으로 답한 경우에만 대화를 저장합니다.
- AI 서버가 늦으면 504, 연결이 안 되면 503, 응답 형식이 틀리면 502로 나눠 안내합니다.

</details>

## 4. 무엇을 얻었나

| 항목 | 결과 |
|---|---|
| AI 내부 평가 | 15문항 중 정답 **7개 → 13개** |
| 통합 테스트 (2026-11-19) | 211건 중 **205건 통과, 실패 0건** |
| 끝내지 못한 6건 | 초기화 오류 4건, 장 마감 뒤라 확인하지 못한 1건, 검토 대기 1건 |

### 한계

- 평가 문항이 15개뿐이라 더 많은 질문으로 확인해야 합니다.
- 숫자는 자동으로 검사하지만, 문장의 뜻이 원문과 맞는지는 사람이 봐야 합니다.

### 배운 점

금융 AI에서는 매끄러운 문장보다 **숫자의 출처와 기준 시점**이 먼저라는 기준이 생겼습니다.

## 실행 방법

**준비물**: Java 21, Maven, Node.js, Python, MariaDB, 그리고 KIS·OpenDART·OpenAI API 키

| 순서 | 할 일 | 안내 |
|---|---|---|
| 1 | DB 만들기, 접속 정보 입력 | [MariaDB 연결 가이드](docs/MariaDB_연결_가이드.md) |
| 2 | API 키 입력 | `backend/src/main/resources/application-local.example.yml`, `ai_server/.env.example` 참고 |
| 3 | 서버 실행 | 아래 명령 |

터미널 세 개에서 저장소 루트를 기준으로 하나씩 실행합니다.

```powershell
# 1. 백엔드 (8080)
.\start-realtime.ps1
```

```powershell
# 2. AI 서버 (8000)
pip install -r ai_server/requirements.txt
.\ai_server\start-ai.ps1
```

```powershell
# 3. 화면 (3000)
cd stock_dashboard
npm install
npm run dev
```

시세 수신 설정은 [실시간 시세 실행 가이드](docs/실시간_시세_실행_가이드.md)를 보세요.

## 폴더 구조

```text
backend/           Spring Boot API, 시세 수신, 인증, 대화 저장
ai_server/         질문 해석, 자료 조회, 답변 생성
stock_dashboard/   Next.js 화면
database/          DB 스키마와 변경 스크립트
docs/              설계서, ERD, 플로우차트, 개발 기록
```

## 문서

[시스템 아키텍처](docs/architecture/System_Architecture.png) · [ERD](docs/database/K-FinCheck_테이블ERD.png) · [AI 대화 흐름](docs/flowcharts/03_AI_대화_처리_흐름.png) · [개발 기록](docs/개발_진행_및_수정_기록.md)
