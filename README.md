<p align="center">
  <img src="./assets/profile-hero.svg" width="100%" alt="사용자 문제를 동작하는 서비스까지 만드는 AI 프로덕트 엔지니어 조병호입니다. 메이아이 System Engineer 2020.09–2024.03, FLICK, Focus Quest, VEREUM" />
</p>

<p align="center">
  <a href="https://app.notion.com/p/49ef3295ed95827aa912819bcc69c2d3"><img src="https://img.shields.io/badge/Portfolio-Notion-24292F?style=flat-square&amp;logo=notion&amp;logoColor=white" alt="Notion 포트폴리오" /></a>
  <a href="https://letshoya.tistory.com/"><img src="https://img.shields.io/badge/Tistory-Engineering_Notes-EB531F?style=flat-square&amp;logo=tistory&amp;logoColor=white" alt="Tistory 기술 블로그" /></a>
  <a href="https://www.linkedin.com/in/%EB%B3%91%ED%98%B8-%EC%A1%B0-393a73240/"><img src="https://img.shields.io/badge/LinkedIn-Byeongho_Cho-0A66C2?style=flat-square" alt="LinkedIn 조병호" /></a>
  <a href="mailto:letshoya@naver.com"><img src="https://img.shields.io/badge/Email-letshoya%40naver.com-24292F?style=flat-square" alt="이메일로 연락하기" /></a>
</p>

## About

**(주)메이아이에서 2020년 9월부터 2024년 3월까지 System Engineer로 일했습니다.** CCTV 기반 AI 방문객 분석 서비스의 신규 매장 도입과 영상 수집 운영을 맡았고, 2023년 LG 베스트샵 20개 매장 도입 프로젝트에 전 지점 참여했습니다.

현재는 가천대학교 컴퓨터공학과에 재학하며 개인 서비스를 기획부터 구현, 배포, 검증까지 직접 만듭니다. 중요하게 보는 기준은 세 가지입니다. **사용자가 이해하고 확정할 수 있는 AI 흐름**, **실패한 뒤에도 이어지는 상태 관리**, **무엇을 검증했고 무엇이 남았는지 구분하는 기록**입니다.

## Selected Projects

### 01. FLICK · 감정에서 시작하는 영화 기록

<a href="https://github.com/hoya0328/flick">
  <img src="./assets/flick.png" width="100%" alt="FLICK: 감정으로 발견하고 Light와 Core로 기록하는 영화 저널" />
</a>

**영화 발견부터 감상 기록, 취향 회고까지 이어지는 영화 저널입니다.** 짧게 남기는 Light와 깊이 정리하는 Core로 기록의 진입 부담을 낮추고, 쌓인 기록을 캘린더와 취향 리포트로 다시 보게 했습니다. 신한대 디자인학과 학생과 협업해 서비스로 발전시켰고, 해당 학생의 졸업작품 기재에도 함께 도움을 준 앱입니다.

- **담당 범위:** 제품 흐름과 기록 모드 기획, Expo 기반 앱·웹 구현, Supabase 인증·데이터 설계, TMDB·Gemini 연동.
- **AI 설계:** Gemini는 사용자가 선택해서 쓰는 보조 기능이고, 저장은 사용자가 확정할 때만 일어납니다. 기록은 비공개가 기본입니다.
- **복구 사례:** 게스트 세션이 만료되면 작성 중이던 초안을 복사하고 새 체험을 시작할 수 있게 바꿨습니다. 운영 베타에서 테스트 게스트 1개로 비공개 Light 기록의 저장, 새로고침 후 복원, 체험 종료를 확인했습니다. [검증 기록](https://github.com/hoya0328/flick/blob/main/docs/GUEST_RECOVERY_2026-11-24.md)
- **현재 상태:** 반응형 웹 베타 공개. 네이티브 배포와 계정 간 접근 경계의 최종 통합 검증은 아직 남아 있습니다.

`Expo` `React Native` `TypeScript` `Supabase` `Gemini`

[웹 베타 사용해 보기 →](https://flick-film-journal--beta.expo.app) · [저장소와 설계](https://github.com/hoya0328/flick)

### 02. Focus Quest · 집중을 이어가는 작은 모험

<a href="https://github.com/hoya0328/focus-quest">
  <img src="./assets/focus-quest.png" width="100%" alt="Focus Quest: 등산·수영·낚시 모험으로 표현하는 집중과 복귀 경험" />
</a>

**집중 시간의 흐름을 픽셀 모험으로 보여주는 포모도로 서비스입니다.** 등산·수영·낚시 장면과 타이머를 연결하고, 중단한 뒤에는 더 짧은 목표로 돌아올 수 있는 Recovery Quest를 설계했습니다.

- **담당 범위:** 집중·중단·복귀 흐름 기획, React UI와 Phaser 장면 구현, 타이머·저장 상태 설계, PWA 구성.
- **핵심 설계:** 타이머는 절대 종료 시각으로 계산하고 화면 연출과 분리해, 새로고침 후에도 남은 시간이 맞게 복구되도록 설계했습니다. 게스트 저장과 계정 동기화는 기록별 버전 충돌을 기준으로 병합합니다. [동기화 제작기](https://letshoya.tistory.com/28)
- **현재 상태:** 웹·PWA 공개. 브라우저별 알림과 실기기 복구 검증을 이어가고 있습니다.

`Next.js` `React` `TypeScript` `Phaser` `Supabase` `Cloudflare Workers`

[서비스 사용해 보기 →](https://focus-quest.hoya0328.workers.dev) · [저장소와 설계](https://github.com/hoya0328/focus-quest)

### 03. VEREUM · 하루 한 장으로 말을 모으는 학습 앱

<a href="https://github.com/hoya0328/VEREUM">
  <img src="./assets/vereum.png" width="100%" alt="VEREUM: 하루 한 장, 새로 알게 된 말을 카드로 모으는 모바일 학습 앱" />
</a>

**하루에 한 장, 짧은 이야기를 읽고 새로 알게 된 말을 카드로 모으는 모바일 중심 웹 앱입니다.** 오늘의 한 장과 3문제 판, 모음·메모·복습·주간판으로 학습이 이어지게 설계했습니다.

- **담당 범위:** 제품 기획, 학습·보상 규칙 설계, 모바일 화면 설계와 구현, 문항·카드 콘텐츠 구성, 서버와 SQLite 데이터 설계.
- **핵심 설계:** 정답을 맞히기 전에는 카드의 신원과 해설이 서버 응답에 담기지 않습니다. 사용자 기록은 서버가 소유하고, 하루 문제 배정과 보상은 중복 지급되지 않도록 처리합니다.
- **검증:** 자동 테스트와 보안 스캔, 모바일 화면 점검을 개발 흐름에 넣었습니다. 실제 사용자 반응과 학습 효과는 아직 측정하지 않았습니다.
- **현재 상태:** 모바일 우선 웹 프로토타입. 네이티브 앱 빌드와 온라인 배포는 아직 하지 않았습니다. 실제 휴대폰 확인과 이용자 관찰이 남아 있습니다.

`Node.js` `SQLite` `JavaScript`

[저장소와 설계](https://github.com/hoya0328/VEREUM)

## Team Projects

세 프로젝트 모두 팀장으로 팀을 이끌었습니다.

- **티치터치** — 디지털 기기가 익숙하지 않은 사용자를 위한 키오스크 연습 서비스입니다. PM·팀장으로 MVP 범위를 조율하고, 서비스 사용 관찰을 진행했습니다.
- **볼럼빗** — 2주라는 일정 제약 안에서 범위를 줄여 7문항 관심·성향 테스트와 6개 결과 화면을 기획했습니다. 팀장으로 서비스 기획을 맡았습니다.
- **LG Aimers 9기 온라인 해커톤** — 팀장으로 참여했고, Phase 1·2 교육을 수료했습니다(2026.06.22–2026.09.02). 팀 검증 분할과 제출 규격 문제에서 얻은 교훈을 [회고](https://letshoya.tistory.com/23)로 남겼습니다.

## Experience & Education

**(주)메이아이 · System Engineer · 2020.09–2024.03**

- **신규 매장 도입 개선:** 매장마다 엔지니어가 방문하던 방식에서, 매장 환경을 사전 조사해 직접 설치할 수 있는 곳을 선별했습니다. 셀프 설치 키트를 기획·구성해 일괄 발송하고, 설치 중 막히는 부분은 원격으로 지원해 여러 지점을 병행 도입했습니다.
- **LG 베스트샵 20개 매장 도입:** 2023년 프로젝트에 전 지점 참여했고, 장비 연결, 영상 수집 확인, 현장 인계와 이슈 대응을 수행했습니다.
- **영상 수집 장애 대응:** 일정 시간 영상이 수집되지 않으면 알림으로 확인하는 운영 절차에 참여하고, 오류 유형별 대응 문서를 작성했습니다.
- **라벨링팀 구성:** 영상 라벨링 인력을 모집해 신규 팀을 꾸리고, 작업 환경 준비와 교육, 초기 운영을 이끌었습니다.

**가천대학교 컴퓨터공학과 · 재학** · **세명컴퓨터고등학교 · 졸업**

## Working Principles

| 단계 | 중요하게 생각하는 것 |
| :--- | :--- |
| AI 흐름 설계 | AI는 제안하고, 저장과 판단은 사용자가 확정하게 합니다. |
| 실패 대응 | 만료, 새로고침, 충돌 같은 실패 상황에서도 사용자의 입력이 남게 설계합니다. |
| 검증 | 확인한 범위와 확인하지 못한 범위를 나눠 문서에 남깁니다. |
| 협업 | 결과물이 다른 사람의 목표(졸업작품, 팀 데모)에도 쓰이도록 범위와 일정을 맞춥니다. |

AI 개발 도구를 구현과 검토에 활용합니다. 문제 정의와 우선순위, 설계 기준을 정하고 결과물의 동작과 한계를 직접 확인하는 일까지 제 작업 범위로 다룹니다.

## Tech Stack

<p>
  <img src="https://img.shields.io/badge/TypeScript-20252B?style=for-the-badge&amp;logo=typescript&amp;logoColor=60A5FA" height="30" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20252B?style=for-the-badge&amp;logo=react&amp;logoColor=61DAFB" height="30" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-20252B?style=for-the-badge&amp;logo=nextdotjs&amp;logoColor=FFFFFF" height="30" alt="Next.js" />
  <img src="https://img.shields.io/badge/Expo-20252B?style=for-the-badge&amp;logo=expo&amp;logoColor=FFFFFF" height="30" alt="Expo" />
  <img src="https://img.shields.io/badge/Phaser-20252B?style=for-the-badge" height="30" alt="Phaser" />
  <img src="https://img.shields.io/badge/Node.js-20252B?style=for-the-badge&amp;logo=nodedotjs&amp;logoColor=6CC24A" height="30" alt="Node.js" />
  <img src="https://img.shields.io/badge/Python-20252B?style=for-the-badge&amp;logo=python&amp;logoColor=FFD166" height="30" alt="Python" />
  <img src="https://img.shields.io/badge/Supabase-20252B?style=for-the-badge&amp;logo=supabase&amp;logoColor=3ECF8E" height="30" alt="Supabase" />
  <img src="https://img.shields.io/badge/PostgreSQL-20252B?style=for-the-badge&amp;logo=postgresql&amp;logoColor=93C5FD" height="30" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLite-20252B?style=for-the-badge&amp;logo=sqlite&amp;logoColor=7DD3FC" height="30" alt="SQLite" />
  <img src="https://img.shields.io/badge/Gemini-20252B?style=for-the-badge&amp;logo=googlegemini&amp;logoColor=8AB4F8" height="30" alt="Google Gemini API" />
  <img src="https://img.shields.io/badge/Git-20252B?style=for-the-badge&amp;logo=git&amp;logoColor=F97360" height="30" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub_Actions-20252B?style=for-the-badge&amp;logo=githubactions&amp;logoColor=60A5FA" height="30" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-20252B?style=for-the-badge&amp;logo=cloudflareworkers&amp;logoColor=FBBF24" height="30" alt="Cloudflare Workers" />
</p>

<details>
<summary><strong>그 외 프로젝트</strong></summary>

<br />

- **[Signal Guild](https://github.com/hoya0328/signal-guild)** — 분석 역할과 주문 권한을 분리한 개인용 AI 투자 운영 시스템입니다. 한국 주식 기반 로컬 파일럿이며 공개 기본값은 실주문 비활성화입니다.
- **Plantmate** — 생활 환경과 취향에 맞는 식물을 발견하고 관리하도록 돕는 서비스 기획입니다.
- **GachonGrow** — 학생들의 프로젝트와 포트폴리오 피드백을 연결하는 커뮤니티 기획입니다.

</details>

## Contact

[Notion 포트폴리오](https://app.notion.com/p/49ef3295ed95827aa912819bcc69c2d3) · [기술 블로그](https://letshoya.tistory.com/) · [LinkedIn](https://www.linkedin.com/in/%EB%B3%91%ED%98%B8-%EC%A1%B0-393a73240/) · [letshoya@naver.com](mailto:letshoya@naver.com)
