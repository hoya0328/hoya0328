<p align="center">
  <img src="./assets/portfolio-hero.png" width="100%" alt="조병호 HOYA | Product Strategy · AI Engineering | Turning complex problems into useful products." />
</p>

<p align="center">
  <a href="https://letshoya.tistory.com/"><img src="https://img.shields.io/badge/Tistory-Engineering_Notes-EB531F?style=flat-square&amp;logo=tistory&amp;logoColor=white" alt="Tistory 기술 블로그" /></a>
  <a href="https://www.linkedin.com/in/%EB%B3%91%ED%98%B8-%EC%A1%B0-393a73240/"><img src="https://img.shields.io/badge/LinkedIn-Byeongho_Cho-0A66C2?style=flat-square" alt="LinkedIn 조병호" /></a>
  <a href="mailto:letshoya@naver.com"><img src="https://img.shields.io/badge/Email-letshoya%40naver.com-24292F?style=flat-square" alt="이메일로 연락하기" /></a>
</p>

## 조병호 | Product & Engineering

**시스템 운영 경험을 바탕으로, 사용자 문제를 서비스의 구조와 동작으로 구체화합니다.**

AI 영상 스타트업 **(주)메이아이에서 약 40개월간 System Engineer로 근무**했습니다. 운영 현장에서 쌓은 관점을 개인 프로젝트로 확장해, 문제 정의와 사용자 흐름 설계부터 프론트엔드·API 구현, 데이터 관리와 운영 문서화까지 연결하고 있습니다.

관심을 두는 지점은 명확합니다. **사용자가 이해할 수 있는 인터페이스, 실패 후 복구할 수 있는 상태 관리, 판단 근거를 추적할 수 있는 시스템**입니다. 아래 세 프로젝트에는 이러한 기준을 서로 다른 제품에 적용한 과정과 설계 결정을 담았습니다.

<p align="center">
  <strong>문제 정의</strong>&nbsp;&nbsp;→&nbsp;&nbsp;
  <strong>서비스 설계</strong>&nbsp;&nbsp;→&nbsp;&nbsp;
  <strong>개발과 검증</strong>&nbsp;&nbsp;→&nbsp;&nbsp;
  <strong>운영과 개선</strong>
</p>

## Selected Projects

### 01. Signal Guild · 개인용 AI 투자 운영 시스템

<a href="https://github.com/hoya0328/signal-guild">
  <img src="./assets/signal-guild.png" width="100%" alt="Signal Guild: 픽셀 오피스에서 살펴보는 분석 역할과 실행 상태" />
</a>

**자동화된 판단을 사람이 이해하고 통제할 수 있도록 설계한 개인용 투자 운영 시스템입니다.** 공시·차트·찬반 검토·위험 관리 역할을 픽셀 오피스로 표현하고, 판단 근거와 주문 차단 사유를 운영 화면에서 확인하도록 구성했습니다.

- **담당 범위:** 제품 기획, 역할 기반 화면 설계, React 운영 UI, FastAPI·SQLite 기반 데이터와 실행 흐름 구현.
- **핵심 설계:** Execution Guardian에 주문 권한을 모으고, 불확실한 응답은 `UNKNOWN`으로 보존해 증권사 기록과 대조합니다. 판단·주문·체결 이력은 추적 가능한 데이터로 관리합니다.
- **현재 상태:** 한국 주식 기반 로컬 파일럿. 공개 기본값은 실주문 비활성화이며, 전략 성과와 장애 복구 품질은 계속 검증하고 있습니다.

`React` `TypeScript` `Python` `FastAPI` `SQLite` `Kiwoom REST API`

[저장소와 설계 보기 →](https://github.com/hoya0328/signal-guild) · [사용 가이드](https://github.com/hoya0328/signal-guild/blob/main/docs/USER_GUIDE.md)

### 02. FLICK · 감정에서 시작하는 영화 기록

<a href="https://github.com/hoya0328/flick">
  <img src="./assets/flick.png" width="100%" alt="FLICK: 감정으로 발견하고 Light와 Core로 기록하는 영화 저널" />
</a>

**영화 발견부터 감상 기록, 취향 회고까지 연결하는 영화 저널입니다.** 짧게 남기는 Light와 깊이 정리하는 Core를 제공해 기록의 진입 부담을 낮추고, 축적한 감상을 캘린더와 취향 리포트로 다시 탐색하도록 설계했습니다.

- **담당 범위:** 제품 흐름과 기록 모드 기획, Expo 기반 앱·웹 구현, Supabase 인증·데이터 설계, TMDB·Gemini 연동.
- **핵심 설계:** AI 보조와 사용자 확정을 분리하고, 비공개 기본값·데이터베이스 접근 정책·로컬 초안 복구를 적용했습니다.
- **현재 상태:** 반응형 웹 베타 공개. 네이티브 배포와 계정 간 접근 경계의 최종 통합 검증을 후속 과제로 관리합니다.

`Expo` `React Native` `TypeScript` `Supabase` `TMDB` `Gemini`

[웹 베타 사용해 보기 →](https://flick-film-journal--beta.expo.app) · [저장소와 설계](https://github.com/hoya0328/flick)

### 03. Focus Quest · 집중을 이어가는 작은 모험

<a href="https://github.com/hoya0328/focus-quest">
  <img src="./assets/focus-quest.png" width="100%" alt="Focus Quest: 등산·수영·낚시 모험으로 표현하는 집중과 복귀 경험" />
</a>

**집중 시간의 흐름을 픽셀 모험으로 보여주는 포모도로 서비스입니다.** 등산·수영·낚시 장면과 타이머를 연결하고, 중단 이후에는 더 짧은 목표로 돌아올 수 있는 Recovery Quest를 설계했습니다.

- **담당 범위:** 집중·중단·복귀 흐름 기획, React UI와 Phaser 장면 구현, 타이머·저장 상태 설계, PWA 구성.
- **핵심 설계:** 타이머 규칙과 화면 연출을 분리하고, 새로고침 복구·게스트 저장·계정 동기화의 책임을 나눴습니다.
- **현재 상태:** 웹·PWA 공개. 브라우저별 알림과 작은 타이머, 다중 계정 캠프의 상호작용 검증을 이어가고 있습니다.

`Next.js` `React` `TypeScript` `Phaser` `Supabase` `Cloudflare Workers`

[서비스 사용해 보기 →](https://focus-quest.hoya0328.workers.dev) · [저장소와 설계](https://github.com/hoya0328/focus-quest)

## Experience & Education

**(주)메이아이 · System Engineer · 약 40개월**

AI 영상 스타트업에서 시스템 엔지니어로 근무했습니다. 이 경험을 바탕으로 프로젝트에서도 운영 상태의 가시성, 오류 발생 후 복구, 변경 이력과 문서화를 중요하게 다룹니다.

**가천대학교 컴퓨터공학과 · 졸업**

컴퓨터공학 전공을 바탕으로 서비스의 화면·데이터·서버 구조를 함께 이해하고, 개인 프로젝트에서 기획·구현·운영을 연결하고 있습니다.

**세명컴퓨터고등학교 · 졸업**

컴퓨터 분야를 진로로 구체화한 출발점으로, 이후 전공 학습과 시스템 엔지니어 경력으로 이어졌습니다.

## Working Principles

| 단계 | 중요하게 생각하는 것 |
| :--- | :--- |
| 문제 정의 | 사용자·상황·불편을 구체화하고, 해결하려는 문제를 한 문장으로 정리합니다. |
| 흐름과 범위 설계 | 핵심 사용 흐름과 최소 구현 범위, 완료 기준을 먼저 정합니다. |
| 구현과 검증 | 정상 동작과 함께 빈 상태, 실패, 재시도, 복구와 접근 권한을 검토합니다. |
| 운영과 개선 | 구현 상태와 검증 결과를 구분하고, 설계 결정과 다음 과제를 문서로 남깁니다. |

AI 개발 도구를 구현과 검토에 활용합니다. 프로젝트의 문제 정의, 우선순위와 설계 기준을 정하고, 결과물의 동작과 제약을 확인하는 과정까지 제 작업 범위로 다룹니다.

## Tech Stack

**Frontend & Mobile**

<p>
  <img src="https://img.shields.io/badge/TypeScript-20252B?style=for-the-badge&amp;logo=typescript&amp;logoColor=60A5FA" height="30" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20252B?style=for-the-badge&amp;logo=react&amp;logoColor=61DAFB" height="30" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-20252B?style=for-the-badge&amp;logo=nextdotjs&amp;logoColor=FFFFFF" height="30" alt="Next.js" />
  <img src="https://img.shields.io/badge/React_Native-20252B?style=for-the-badge&amp;logo=react&amp;logoColor=61DAFB" height="30" alt="React Native" />
  <img src="https://img.shields.io/badge/Expo-20252B?style=for-the-badge&amp;logo=expo&amp;logoColor=FFFFFF" height="30" alt="Expo" />
  <img src="https://img.shields.io/badge/Phaser-20252B?style=for-the-badge" height="30" alt="Phaser" />
  <img src="https://img.shields.io/badge/PWA-20252B?style=for-the-badge&amp;logo=pwa&amp;logoColor=C4B5FD" height="30" alt="Progressive Web App" />
</p>

**Backend & Data**

<p>
  <img src="https://img.shields.io/badge/Python-20252B?style=for-the-badge&amp;logo=python&amp;logoColor=FFD166" height="30" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-20252B?style=for-the-badge&amp;logo=fastapi&amp;logoColor=5EEAD4" height="30" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-20252B?style=for-the-badge&amp;logo=postgresql&amp;logoColor=93C5FD" height="30" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLite-20252B?style=for-the-badge&amp;logo=sqlite&amp;logoColor=7DD3FC" height="30" alt="SQLite" />
  <img src="https://img.shields.io/badge/Supabase-20252B?style=for-the-badge&amp;logo=supabase&amp;logoColor=3ECF8E" height="30" alt="Supabase" />
</p>

**AI & External APIs**

<p>
  <img src="https://img.shields.io/badge/Gemini-20252B?style=for-the-badge&amp;logo=googlegemini&amp;logoColor=8AB4F8" height="30" alt="Google Gemini API" />
  <img src="https://img.shields.io/badge/TMDB-20252B?style=for-the-badge&amp;logo=themoviedatabase&amp;logoColor=01D277" height="30" alt="TMDB API" />
  <img src="https://img.shields.io/badge/OpenDART-20252B?style=for-the-badge" height="30" alt="OpenDART 공시 API" />
  <img src="https://img.shields.io/badge/Kiwoom_REST_API-20252B?style=for-the-badge" height="30" alt="Kiwoom REST API" />
</p>

**Delivery & Operations**

<p>
  <img src="https://img.shields.io/badge/Git-20252B?style=for-the-badge&amp;logo=git&amp;logoColor=F97360" height="30" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub_Actions-20252B?style=for-the-badge&amp;logo=githubactions&amp;logoColor=60A5FA" height="30" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-20252B?style=for-the-badge&amp;logo=cloudflareworkers&amp;logoColor=FBBF24" height="30" alt="Cloudflare Workers" />
</p>

<sub>공개 프로젝트에서 사용한 기술입니다. 적용 범위와 설계 결정은 각 저장소에 정리했습니다.</sub>

<details>
<summary><strong>그 외에 기획한 서비스</strong></summary>

<br />

- **Plantmate** — 생활 환경과 취향에 맞는 식물을 발견하고 관리하도록 돕는 서비스입니다.
- **TitchTitch** — 디지털 기기가 익숙하지 않은 사용자를 위한 키오스크 연습 서비스입니다.
- **GachonGrow** — 학생들의 프로젝트와 포트폴리오 피드백을 연결하는 커뮤니티입니다.


</details>

---

## Contact

사용자 경험과 시스템 운영을 함께 고민하는 제품 개발에 관심이 있습니다.

[기술 블로그](https://letshoya.tistory.com/) · [LinkedIn](https://www.linkedin.com/in/%EB%B3%91%ED%98%B8-%EC%A1%B0-393a73240/) · [letshoya@naver.com](mailto:letshoya@naver.com)
