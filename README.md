<h1>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./assets/hero-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="./assets/hero-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="이재엽(Jae Yeup Lee). AI 시대에 설계 · 문서 · 지식을 잇는 사람이 된다. 지식 증강을 공부하고 준비하고 있습니다.">
</picture>
</h1>

**누구** &nbsp;우송대학교에서 컴퓨터정보 · 보안을 공부합니다. 고등학교 방송부 총괄 PD와 영상 편집을 거쳐 개발로 왔고, 해군 병장으로 만기 전역했습니다.

**만드는 것** &nbsp;AI와 일할 때 설계 · 문서 · 배운 것이 남게 돕는 도구를 만듭니다.

**배우는 법** &nbsp;만들며 배우고, 낱말은 매일 꺼내 보고, 설명할 수 있어야 내 것으로 칩니다.

**가려는 곳** &nbsp;개발자로 시작해, 길게는 IT 기획 · 업무 분석 · 설계를 하려 합니다.

[포트폴리오](https://gamercross.github.io/) · [English](https://gamercross.github.io/en/) · [커리어 로드맵](https://gamercross.github.io/career-roadmap/) · [LinkedIn](https://www.linkedin.com/in/leejaeyeub/) · [Instagram](https://www.instagram.com/jaeyeob98/) · [X(트위터)](https://x.com/gamercross98)

## 만든 것

| 이름 | 무엇이고, 제 몫은 무엇인가 |
|---|---|
| **[Floe](https://github.com/2026-Codyssey-Final-Proj/Final-Proj)** | AI에게 코드를 맡기는 사람이 끝까지 만들게 돕는 데스크톱 앱. 5인 팀의 팀장으로 총괄과 AI 연동을 맡았습니다. [릴리스](https://github.com/2026-Codyssey-Final-Proj/Final-Proj/releases) · [작품 소개](https://gamercross.github.io/work/floe/) |
| **[archi-board](https://github.com/gamercross/archi-board)** | 코드와 문서를 읽어 아키텍처 보드 한 장을 그리는 Claude Code 스킬. 혼자 만들었습니다. [예시 보드](https://gamercross.github.io/archi-board/) |
| **[knowledge-engine](https://github.com/gamercross/knowledge-engine)** | 생각 · 작업 · 일정 기록을 정보에서 지식으로 올리는 Claude Code 스킬 여덟. 혼자 만들었습니다. |
| **[DOTCI](https://gamercross.github.io/work/dotci/)** | 캠퍼스 장소에 도착하면 선배의 쪽지가 열리는 신입생용 웹. 3인 팀에서 QA · 시각 디자인 · 발표를 맡았습니다. |

## 옆에서 배우고, 이제 혼자 해 봅니다

1. **옆에서 배움.** AWS 배포는 Floe에서 처음 배웠습니다. 클라우드 컴퓨팅 수업의 팀 과제였고, 저는 정하고, 올리고, 발표하는 몫을 맡았습니다. 나머지는 팀으로 했습니다.
2. **혼자 해 보는 중.** 코디세이 AI 올인원 본과정에서는 혼자 공부해서 배포까지 해 보고 있습니다. 아직 진행 중입니다.
3. **그 사이 잇기.** 백엔드 네 단계를 스스로 짜서 수업과 제 작업으로 채워 갑니다. 데이터베이스 단계는 수업의 팀 과제인 캠핑카 대여 웹으로 마쳤습니다.

```mermaid
%%{init: {'flowchart': {'rankSpacing': 24}}}%%
flowchart TB
  accTitle: 백엔드 과정의 차례
  accDescr: 데이터베이스는 2026년 1학기에 마쳤고, 클라우드는 2026년 2학기 수업에서 했습니다. 원리 이론은 2026년 12월부터, Java는 2027년입니다.
  A["데이터베이스<br/>2026-1 · 끝"] --> B["클라우드<br/>2026-2 · 수업"]
  B --> C["원리 이론<br/>2026.12부터"]
  C --> D["Java<br/>2027"]

  classDef box fill:#E4E8F2,stroke:#434C66,color:#1B2238
  classDef next fill:#F0DC48,stroke:#5C5200,color:#1B2238
  class A,B,D box
  class C next
```

### 옆에서 배운 것: Floe 데모를 AWS에 배포

팀 과제 가운데 제가 정하고 실행한 부분만 적었습니다. &nbsp;[데모 사이트 열기](https://d2ai5qb4183u6q.cloudfront.net)

```mermaid
flowchart TB
  accTitle: Floe 데모 배포 그림
  accDescr: 방문자는 CloudFront를 거쳐서만 S3의 사이트 파일을 봅니다. S3, CloudFront, IAM 그룹과 예산 알림은 Terraform으로 만들었습니다.
  V["방문자"] --> CF["CloudFront<br/>HTTPS · OAC"]
  CF --> S3["S3, 비공개<br/>site 칸만 읽힘"]
  TF["Terraform<br/>plan, apply"] -.-> CF
  TF -.-> S3
  TF -.-> G["IAM 그룹<br/>예산 알림"]

  classDef box fill:#E4E8F2,stroke:#434C66,color:#1B2238
  classDef tool fill:#F0DC48,stroke:#5C5200,color:#1B2238
  class V,CF,S3,G box
  class TF tool
```

실선은 방문자의 요청이 지나는 길, 점선은 Terraform으로 만든 것입니다.

- **정하기.** 배포 길을 먼저 문서로 정하고, 도구마다 맡는 역할을 나눴습니다.
- **올리기.** AWS CloudShell에서 Terraform plan으로 미리 본 뒤 apply해, 사이트를 처음 배포했습니다.
- **지키기.** 팀원마다 IAM 계정을 나눠 주고 루트에 MFA를 걸었습니다. 막힌 권한은 하나만 더하고, 월 예산 알림을 켰습니다.
- **말하기.** 팀의 PM과 발표를 맡았습니다.

Terraform 코드와 배포 스크립트는 AI(Claude)와 함께 만들었습니다. 결정과 실행, 계정 설정은 제 손으로 했습니다.

### 이렇게 준비하고 공부했습니다

1. **수업 실습으로 바탕 잡기.** EC2 서버, 도메인, 로드 밸런서, RDS, S3와 CloudFront, 그리고 다 쓴 자원 지우기까지 다뤘습니다.
2. **내 것에 대 보기.** 데모는 정적 파일뿐이라, 서버 없이 S3와 CloudFront로 올렸습니다.
3. **발표로 설명해 보기.** 왜 이렇게 만들었는지 대본과 예상 질문을 준비했습니다.
4. **모자란 원리 골라내기.** DNS, TLS, CI/CD처럼 따로 파야 할 원리 일곱을 골랐습니다. [원리 책](https://github.com/gamercross/major-notes/blob/main/%EA%B3%B5%EB%B6%80%EA%B3%BC%EC%A0%95/%EC%9B%90%EB%A6%AC%EC%B1%85/README.md) 1 · 2장을 써 두었고, 공부는 이제 시작입니다.

## PELOVA

만들기 전에 함께 정하고, 보안 점검을 통과해야 실행되는 바이브코딩 데스크톱 앱을 내건 팀 프로젝트입니다. 저는 QA(만든 것이 제대로 도는지 확인하는 일)를 맡았고, 팀은 우송대학교 2026년도 제2회 AI·SW 창업아이디어 경진대회에서 <strong>2위(교내상)</strong>를 했습니다.

## 코디세이

| 과정 | 지금 |
|---|---|
| AI 네이티브 1기 (2026.07 ~ 11) | 수료 |
| AI 올인원 1기 입학연수 (2026.10 ~ 11) | 수료 |
| AI 올인원 1기 본과정 | 진행&nbsp;중 |

**네이티브에서 만든 것**

- AI 도구: [회의록 요약 프롬프트](https://github.com/gamercross/LLM-Prompt-Engineering) · [AI 브랜드 광고](https://github.com/gamercross/AI-Brand-Advertisement-Project) · [노코드 업무 자동화](https://github.com/gamercross/No-Code-Workflow-Automation-Project)
- 프로그램: [프롬프트 관리 앱](https://github.com/gamercross/My-Prompt-Manager) · [여행 도우미](https://github.com/gamercross/K-Travel-Assistant) · [서울 기온 분석](https://github.com/gamercross/seoul-temperature-analysis) · [데이터를 아는 AI 비서](https://github.com/gamercross/data-ai-assistant)
- 시험과 비교: [Floe로 다시 풀기 1](https://github.com/gamercross/test-1) · [Floe로 다시 풀기 2](https://github.com/gamercross/test-2) · [출발점 비교 실험](https://github.com/gamercross/Final-Proj-Result)
- 파이널: 팀 프로젝트 [Floe](https://github.com/2026-Codyssey-Final-Proj/Final-Proj)

**입학연수에서 만든 것** &nbsp;[Docker 작업실](https://github.com/gamercross/codyssey-1-1) · [파이썬 퀴즈 게임](https://github.com/gamercross/codyssey-1-2) · [작은 NPU 시뮬레이터](https://github.com/gamercross/codyssey-1-3)

미션 전체는 [codyssey 모음](https://github.com/gamercross/codyssey)에 차례대로 있습니다.

## 스터디와 학교 공부

- **학교 전공.** 2023년에 파이썬 알고리즘 · 웹 · 컴퓨터 개론 · C/C++ 집중 과정, 2026년에 데이터베이스 · 네트워크 · 임베디드 · C++ · 리눅스 · 클라우드 · 소프트웨어 공학. [과목별 정리](https://github.com/gamercross/major-notes)
- **혼자 잇는 과정.** 수학(이산수학부터, 시작 전) · 원리 책(18장 가운데 2장 씀) · 백엔드 네 단계(2단계 끝). [공부 허브](https://github.com/gamercross/study)
- **함께 읽기.** 2025년 여름, SUSC 대학연합동아리에서 게임과 AI 논문 읽기 스터디를 했습니다.
- **학과 동아리.** WebWizard를 2023년에 동료들과 다시 세웠고, 2026년 2학기에 신입을 모아 OT를 열었습니다.

## 수상

- **교내상 1위**, DOTCI. 2026 비교과 연계 창의융합 협력학습 경진대회(우송대학교)
- **교내상 2위**, PELOVA. 2026년도 제2회 AI·SW 창업아이디어 경진대회(우송대학교)
- **교내상 2위**, DOTCI. 2026년도 하반기 SW중심대학 오픈소스 AI·SW활용 경진대회(우송대학교)
- **대외수상 본선 우수상**, Floe. 2026 대전 창업 One 클럽 AI 바이브코딩 아이디어 경진대회(한남대학교 HUSS 사업단)
