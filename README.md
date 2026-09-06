<p align="center">
  <img src="./assets/portfolio-hero.png" width="100%" alt="HOYA — 기획의 이유부터, 실제로 쓰이는 서비스까지" />
</p>

<p align="center">
  <a href="https://letshoya.tistory.com/"><img src="https://img.shields.io/badge/Engineering_Notes-Tistory-167452?style=flat-square" alt="기술 블로그" /></a>
  <a href="mailto:letshoya@naver.com"><img src="https://img.shields.io/badge/Contact-letshoya%40naver.com-315b46?style=flat-square" alt="이메일" /></a>
  <img src="https://img.shields.io/badge/Focus-Product_%26_Engineering-658c36?style=flat-square" alt="프로덕트 기획과 개발" />
</p>

## 안녕하세요, HOYA입니다.

사용자의 불편을 발견하고, 그 문제를 실제로 사용할 수 있는 서비스로 구체화하는 일을 좋아합니다. 컴퓨터공학을 전공했고, AI 영상 스타트업에서 약 40개월간 System Engineer로 일했습니다.

지금은 서비스 기획과 개발을 연결하는 프로젝트를 만들고 있습니다. 기능이 동작하는 것에서 한 걸음 더 나아가, **사용자가 이해하기 쉬운 화면인지, 예외 상황에서도 믿고 사용할 수 있는지, 다음 개선을 위한 기록이 남는지**를 함께 고민합니다.

이곳에는 직접 기획하고 구현을 이어가는 서비스와 그 과정에서 내린 설계 결정을 정리했습니다. AI 개발 도구도 활용하고 있으며, 프로젝트별 구현 범위와 아직 검증이 필요한 부분은 각 저장소에 구분해 두었습니다.

<p align="center">
  <strong>문제 정의</strong>&nbsp;&nbsp;→&nbsp;&nbsp;
  <strong>서비스 설계</strong>&nbsp;&nbsp;→&nbsp;&nbsp;
  <strong>개발과 검증</strong>&nbsp;&nbsp;→&nbsp;&nbsp;
  <strong>운영과 개선</strong>
</p>

## Selected projects

### 01. Signal Guild · 개인용 AI 투자 운영 시스템

<a href="https://github.com/hoya0328/signal-guild">
  <img src="https://raw.githubusercontent.com/hoya0328/signal-guild/main/docs/assets/portfolio-banner.png" width="100%" alt="Signal Guild — 여러 시선이 모여 하나의 투자 결정을 만듭니다" />
</a>

자동매매가 무엇을 근거로 판단하고, 어떤 조건에서 주문을 멈추는지 직접 이해할 수 있는 서비스를 만들고 있습니다. 공시·차트·찬반 검토·위험 관리 역할을 픽셀 길드원으로 표현해 복잡한 상태를 하나의 오피스에서 살펴볼 수 있도록 구성했습니다.

- **기획의 중심:** 매매 결과뿐 아니라 판단 근거, 차단 이유, 운영 상태를 확인할 수 있는 경험입니다.
- **설계에서 다룬 문제:** 분석과 실제 주문 권한을 분리하고, 불확실한 주문은 재전송하기 전에 증권사 기록과 대조하도록 했습니다.
- **현재 단계:** 한국 주식 기반의 개인용 로컬 운용·검증 단계입니다. 공개 저장소의 기본 설정은 실주문 비활성화이며, 수익 성과를 입증한 서비스는 아닙니다.

`React` `TypeScript` `Python` `FastAPI` `SQLite` `Kiwoom REST API`

[저장소와 설계 보기 →](https://github.com/hoya0328/signal-guild) · [사용 가이드](https://github.com/hoya0328/signal-guild/blob/main/docs/USER_GUIDE.md)

### 02. FLICK · 감정에서 시작하는 영화 기록

<a href="https://github.com/hoya0328/flick">
  <img src="https://raw.githubusercontent.com/hoya0328/flick/main/docs/assets/portfolio-banner.png" width="100%" alt="FLICK — 발견은 가볍게, 감상은 오래 남도록" />
</a>

별점만 남기기에는 아쉽고, 매번 긴 리뷰를 쓰기에는 부담스러운 순간에서 출발했습니다. 감정 키워드로 영화를 발견하고, Light와 Core 중 상황에 맞는 방식으로 기록한 뒤, 캘린더와 취향 리포트에서 다시 꺼내볼 수 있도록 만들었습니다.

- **기획의 중심:** 발견 → 감상 → 기록 → 회고 → 재발견이 이어지는 사용 흐름입니다.
- **설계에서 다룬 문제:** AI는 질문과 초안 정리만 돕고, 저장·공개는 사용자가 결정합니다. 비공개 기본값과 데이터베이스 권한 검사를 함께 적용했습니다.
- **현재 단계:** 반응형 웹 베타를 공개했습니다. 네이티브 배포와 계정 경계의 최종 통합 검증은 다음 과제로 남겨두었습니다.

`Expo` `React Native` `TypeScript` `Supabase` `TMDB` `Gemini`

[웹 베타 사용해 보기 →](https://flick-film-journal--beta.expo.app) · [저장소와 설계](https://github.com/hoya0328/flick)

### 03. Focus Quest · 집중을 이어가는 작은 모험

<a href="https://github.com/hoya0328/focus-quest">
  <img src="https://raw.githubusercontent.com/hoya0328/focus-quest/main/docs/assets/portfolio-banner.png" width="100%" alt="Focus Quest — 오늘의 집중이 작은 모험이 되도록" />
</a>

집중을 강제하기보다 다시 돌아오고 싶은 화면을 만들고 싶었습니다. 등산·수영·낚시를 떠나는 캐릭터와 함께 시간을 보내고, 도중에 멈추더라도 더 짧은 목표로 다시 시작할 수 있는 포모도로 서비스입니다.

- **기획의 중심:** 완주 횟수만큼이나 중단 이후의 복귀 경험을 중요하게 다룹니다.
- **설계에서 다룬 문제:** 타이머와 모험 장면의 상태를 연결하고, 새로고침 복구·게스트 저장·로그인 동기화의 경계를 나눴습니다.
- **현재 단계:** 웹·PWA를 공개했습니다. 저장소에 추가된 일부 기능의 실제 상호작용 QA와 배포 상태는 인수인계 문서에 별도로 기록합니다.

`Next.js` `React` `TypeScript` `Phaser` `Supabase` `Cloudflare Workers`

[서비스 사용해 보기 →](https://focus-quest.hoya0328.workers.dev) · [저장소와 설계](https://github.com/hoya0328/focus-quest)

## 프로젝트를 진행하는 방식

| 단계 | 중요하게 생각하는 것 |
| :--- | :--- |
| 문제 정의 | 어떤 순간에 누가 불편한지, 기존 방식에서 무엇이 부족한지 먼저 정리합니다. |
| 흐름과 범위 설계 | 핵심 사용 흐름과 MVP를 정하고, 이번에 만들지 않을 기능도 함께 구분합니다. |
| 구현과 검증 | 정상 흐름뿐 아니라 빈 화면, 실패, 복구, 권한 경계까지 확인합니다. |
| 운영과 개선 | 사용 기록과 오류를 바탕으로 다음 우선순위를 정하고, 결정의 이유를 문서에 남깁니다. |

## 프로젝트에 사용한 기술

**Frontend & Experience**

TypeScript · React · React Native · Expo · Next.js · Phaser · PWA

**Backend & Data**

Python · FastAPI · PostgreSQL · SQLite · Supabase

**Delivery & Operations**

Git · GitHub Actions · Cloudflare Workers · 로컬 운영 자동화

도구의 개수보다는 서비스에 필요한 이유와 운영 부담을 기준으로 기술을 선택하려고 합니다. 각 저장소의 README와 설계 문서에 선택 배경과 현재 제약을 함께 정리했습니다.

<details>
<summary><strong>그 외에 기획한 서비스</strong></summary>

<br />

- **Plantmate** — 생활 환경과 취향에 맞는 식물을 발견하고 관리하도록 돕는 서비스입니다.
- **TitchTitch** — 디지털 기기가 익숙하지 않은 사용자를 위한 키오스크 연습 서비스입니다.
- **GachonGrow** — 학생들의 프로젝트와 포트폴리오 피드백을 연결하는 커뮤니티입니다.

이 프로젝트들은 현재 공개 중인 세 서비스와 구분해 소개합니다.

</details>

---

기획과 개발 과정에서 나누고 싶은 이야기가 있다면 편하게 연락해 주세요.

[기술 블로그](https://letshoya.tistory.com/) · [letshoya@naver.com](mailto:letshoya@naver.com)
