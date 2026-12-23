# 🏆 AI 코딩 프롬프트 TOP 3 정리

관련 X 게시물과 공식 블로그, RELAI 실험 자료를 확인해 **공개된 원문 프롬프트와 실제 복사해서 사용할 수 있는 확장 프롬프트**로 정리했습니다.

|순위|핵심 기법|활용 목적|
|---|---|---|
|🥉 3위|실시간 조절판 자동 생성|반복적인 수정 요청 최소화|
|🥈 2위|AI 영상 기반 3D 게임 구현|영상으로 개발 요구사항 전달|
|🥇 1위|프롬프트 감사 및 최적화|토큰 절약, 작업 정확도 향상|

---

# 🥉 3위. 실시간 조절판 생성 프롬프트

**출처** [@chetanankola](https://x.com/chetanankola/status/2133864895154393451) · [Thunder 데모](https://thunder.3ditions.com/)

Three.js WebGPU로 실시간 그래픽을 구현하면서 AI에게 개발용 조절 도구까지 함께 제작하도록 요청한 사례입니다.

### 📌 실제 공개된 원문

> Expose all meaningful parameters as live controls, group them by feature, and let me save presets and toggle between before and after.

### 한글 번역

```
모든 의미 있는 매개변수를 실시간으로 조절할 수 있도록 만들어줘.

기능별로 그룹화하고, 프리셋을 저장할 수 있게 해줘.
변경 전과 변경 후를 전환하면서 비교할 수 있도록 구현해줘.
```

작성자는 기존에 50번 정도 프롬프트를 주고받아야 했던 작업을 슬라이더 조작으로 몇 초 만에 해결할 수 있었다고 설명했습니다.

### 🚀 실전 확장 프롬프트

```
현재 프로젝트에 실시간 개발자용 컨트롤 패널을 추가해줘.

1. 조절 가능한 모든 주요 매개변수를 찾아서 UI로 노출해줘.

2. 기능별로 그룹화해줘.
   - Lighting : 밝기, 색상, 그림자
   - Materials : 재질, 반사율, 투명도
   - Physics : 중력, 속도, 마찰력
   - Camera : 위치, 시야각, 줌
   - Weather : 안개, 비, 바람
   - Post Processing : Bloom, 대비, 채도
   - Animation : 속도, 강도, 지속시간

3. 슬라이더, 토글, 색상 선택기 등을 제공해줘.

4. 변경 사항은 새로고침 없이 즉시 반영해줘.

5. 다음 기능을 포함해줘.
   - 프리셋 저장 및 불러오기
   - 초기값 복원
   - Before / After 비교
   - JSON 설정 내보내기 및 가져오기
   - 실행 취소 및 다시 실행
   - 패널 숨기기 단축키

6. 최종 설정값을 실제 프로젝트 기본값으로 적용할 수 있게 해줘.

7. 프로덕션 빌드에서는 개발자 패널을 제외해줘.

기존 기능과 디자인은 유지하면서 구현하고
실제로 모든 컨트롤이 작동하는지 검증해줘.
```

### 💡 일반 웹 개발에도 적용 가능

|개발 분야|실시간 조절 항목|
|---|---|
|React 웹사이트|여백, 폰트, 색상, 모서리|
|관리자 페이지|테이블 크기, 차트, 레이아웃|
|대시보드|그래프 색상, 간격, 데이터 표시|
|애니메이션|속도, 지연, 이징|
|3D 웹|카메라, 조명, 물리 효과|

**핵심은 AI에게 결과물과 함께 결과물을 직접 수정할 수 있는 도구까지 만들게 하는 것입니다.**

---

# 🥈 2위. 가짜 AI 영상 → 실제 3D 게임

### 관련 사례

|구분|Ethan Mollick|Bad Decisions Studio|
|---|---|---|
|입력|가상의 도시 건설 게임 영상|AI 생성 공포 게임 영상|
|사용 기술|Gemini Helium|Muse 2, Unreal Engine 5|
|결과|플레이 가능한 도시 건설 게임|플레이 가능한 공포 게임|
|제작 방식|한 번의 요청으로 구현했다고 소개|하루 만에 제작했다고 소개|

- [@emollick 게시물](https://x.com/emollick/status/2133973655617150994)
- [Capriccio 실제 플레이](https://capriccio-vestigia.netlify.app/)
- [@badxstudio 게시물](https://x.com/badxstudio/status/2133850212523479528)

두 사례 모두 전체 입력 프롬프트는 확인되지 않아 아래는 공개된 제작 방식을 바탕으로 재구성했습니다.

## STEP 1. AI로 게임 콘셉트 영상 생성

```
Create a cinematic gameplay concept video of an original
3D city-building game inspired by Giovanni Battista Piranesi's
architectural drawings.

Include monumental stone architecture, interconnected bridges,
impossible staircases, massive arches, ancient ruins,
and atmospheric volumetric lighting.

Show an isometric camera smoothly rotating around the city.

Demonstrate actual gameplay concepts such as placing buildings,
connecting bridges, expanding structures and modifying terrain.

Include a minimal and elegant game interface.

Make it look like authentic gameplay footage from a fully
functional modern 3D game.
```

## STEP 2. 영상을 첨부하고 실제 게임 구현 요청

```
첨부한 영상은 내가 생성한 가상의 게임 콘셉트 영상이다.

이 영상을 분석하여 실제 플레이 가능한
오리지널 3D 게임으로 구현해줘.

먼저 다음 요소를 분석해줘.

1. 비주얼
   - 전체적인 아트 스타일
   - 색상 팔레트
   - 조명과 그림자
   - 오브젝트와 공간 구성
   - 카메라 움직임

2. 게임 시스템
   - 플레이어 조작 방식
   - 핵심 게임 메커니즘
   - 오브젝트 상호작용
   - 게임 진행 방식
   - UI와 HUD

3. 기술 구현
   - Three.js 또는 적절한 3D 엔진 사용
   - 실제 3D 공간 및 오브젝트 구현
   - 카메라 회전, 이동, 확대 및 축소
   - 충돌 처리 및 물리 효과
   - 실시간 사용자 입력 처리

4. 구현 요구사항
   - 영상의 분위기와 시각적 특징을 반영
   - 영상에 없는 부분은 일관성 있게 설계
   - 실제 게임 로직 구현
   - 직접 조작 가능한 상태로 완성
   - 필요한 오리지널 에셋 생성

5. 검증
   - 직접 실행하고 오류 수정
   - 주요 게임 기능 테스트
   - 첨부 영상과 구현 결과 비교
   - 차이점을 분석하고 개선

모든 핵심 기능이 정상 작동할 때까지 진행해줘.
```

## STEP 3. 완성도 개선

```
현재 구현 결과와 처음 첨부한 레퍼런스 영상을 비교해줘.

카메라 구도, 조명, 재질, 색상, 공간감,
애니메이션, UI, 상호작용을 항목별로 평가해줘.

차이가 큰 부분부터 우선순위를 정해서 수정하고,
각 수정 후 실제 실행 화면을 확인해줘.

모든 주요 시각적 설정은 실시간 컨트롤 패널에서
직접 조절할 수 있도록 만들어줘.
```

여기서 **3위 프롬프트까지 결합**하면 세부 디자인을 직접 조절할 수 있습니다.

---

# 🥇 1위. 프롬프트 다이어트 및 AI 에이전트 최적화

### 공식 출처

- [Claude 공식 블로그 – Rethinking Claude Code Best Practices](https://claude.dev/blog/rethinking-claude-code-best-practices/)
- [RELAI – 인기 스킬 6종 성능 실험](https://relai.ai/blog/1-2m-github-stars-6-skills-most-made-claude-code-codex-and-antigravity-worse)
- [@ClaudeDevs](https://x.com/ClaudeDevs)
- [@JJBondBuilds](https://x.com/JJBondBuilds)
- [@FeiziSoheil](https://x.com/FeiziSoheil)

JJBondBuilds의 해당 게시물 원문은 별도로 확인되지 않아 공식 자료를 중심으로 정리했습니다.

## 1. Claude Code 공식 명령어

```
/doctor prompt-audit
```

현재 사용하는 모델을 기준으로 `CLAUDE.md`와 설치된 스킬을 점검하는 명령어입니다.

- 불필요해진 지침
- 과거 모델을 위해 작성한 규칙
- 중복되거나 충돌하는 지시사항
- 존재하지 않는 파일을 참조하는 지침
- 지나치게 광범위하게 적용되는 규칙

공식 설명에 따르면 사용자가 허용하기 전까지 파일을 변경하지 않습니다.

## 2. RELAI 1,260회 실험 결과

2026년 12월 17일 공개된 실험입니다.

|실험 항목|내용|
|---|---|
|실제 버그 수정 문제|15개|
|테스트한 에이전트 구성|4개|
|인기 스킬|6개|
|기본 설정 포함|7가지|
|반복 횟수|3회|
|**총 실행 횟수**|**1,260회**|

### 실험 결과

|결과|조합 수|비율|
|---|--:|--:|
|🔴 병합 가능한 수정 결과 감소|18개|75%|
|🟡 동일|2개|8.3%|
|🟢 개선|4개|16.7%|

Codex에서는 테스트한 스킬에 따라 실행 비용이 6~138% 증가했습니다. 다만 실제 버그 수정 과제 15개를 대상으로 한 결과이므로 모든 프로젝트와 스킬에 동일하게 적용되지는 않습니다.

[RELAI 실험 원문](https://relai.ai/blog/1-2m-github-stars-6-skills-most-made-claude-code-codex-and-antigravity-worse)

---

## 3. Codex에서도 사용 가능한 Prompt Audit 프롬프트

**현재 사용 중인 Codex에서는 아래 프롬프트를 그대로 활용할 수 있습니다.** Claude 전용 명령어의 취지를 응용한 버전입니다.

```
현재 프로젝트의 AI 에이전트 설정을 전체적으로 감사해줘.

목표는 불필요한 토큰 사용을 줄이고,
작업 정확도와 코드 품질을 높이는 것이다.

다음 파일 및 설정을 조사해줘.

- AGENTS.md
- CLAUDE.md
- SKILL.md
- .codex/
- .claude/
- .cursor/rules/
- 프로젝트별 AI 지침 및 설정 파일

민감한 인증정보와 비밀값은 출력하지 마.

다음 기준으로 각 지침을 평가해줘.

1. 최신 AI 모델이 이미 알고 있는 일반적인 지식
2. 중복된 지시사항
3. 서로 충돌하는 규칙
4. 현재 프로젝트와 관련 없는 지침
5. 더 이상 존재하지 않는 파일과 경로
6. 과거 모델의 한계를 보완하기 위한 지침
7. 지나치게 강제적인 ALWAYS, NEVER 규칙
8. 불필요하게 긴 설명과 예시
9. 자동화된 테스트나 린터로 대체 가능한 규칙
10. 매 작업마다 로드할 필요가 없는 스킬

각 항목을 다음과 같이 분류해줘.

- KEEP : 반드시 유지
- REMOVE : 삭제 권장
- SIMPLIFY : 간소화 권장
- MOVE : 별도 문서나 스킬로 분리
- AUTOMATE : 테스트, 린터, Hook으로 자동화

결과는 다음 표로 작성해줘.

파일명 | 기존 내용 | 문제점 | 분류 | 개선안 | 근거

추가로 다음 내용을 제공해줘.

- 현재 지침의 예상 토큰 수
- 최적화 후 예상 토큰 수
- 예상 절감률
- 최적화된 AGENTS.md 초안
- 제거 시 발생할 수 있는 위험

보안 규칙, 프로젝트 고유의 제약사항,
실제로 필요한 빌드 명령어와 테스트 명령어는 보존해줘.

우선 분석 결과와 변경 제안만 제공하고
실제 파일은 수정하지 마.
```

---

## 4. Claude 공식 권장사항 11가지

[공식 블로그](https://claude.dev/blog/rethinking-claude-code-best-practices/)의 내용을 요약하면 다음과 같습니다.

|번호|권장사항|
|---|---|
|1|불필요한 지침 제거|
|2|Auto Mode를 활용한 명령어 승인 관리|
|3|되돌릴 수 없는 작업에 Deny 규칙 설정|
|4|Sandbox에서 명령어 실행|
|5|장시간 작업은 클라우드 환경 활용|
|6|반드시 통과해야 하는 검증 조건 설정|
|7|Hook을 활용한 자동 검증|
|8|모든 PR에 동일한 CI 적용|
|9|PR에 AI 코드 리뷰 적용|
|10|여러 세션을 조율하여 작업|
|11|충분히 큰 단위의 작업 위임|

---

# ⭐ 실무에서 가장 추천하는 통합 프롬프트

현재 진행하는 프론트엔드·백엔드 프로젝트에도 적용하기 좋은 형태입니다.

```
현재 프로젝트의 구조와 기존 구현을 먼저 파악해줘.

목표
[구현하고 싶은 기능 작성]

요구사항
- 기존 아키텍처와 코딩 스타일 유지
- 기존 기능과 API 호환성 유지
- 불필요한 의존성 및 변경 최소화
- 프로젝트 고유의 보안 정책 준수
- 조절이 필요한 UI 설정은 실시간 컨트롤 제공

완료 조건
- 요구사항 전체 구현
- 빌드 성공
- 기존 테스트 통과
- 신규 기능 테스트 추가
- 주요 예외 상황 검증
- 프론트엔드는 실제 실행 화면 확인
- 백엔드는 API 동작 검증

작업 중 발견한 오류는 직접 수정하고 다시 검증해줘.

최종적으로 다음 내용을 간결하게 보고해줘.

1. 구현한 기능
2. 변경한 파일
3. 테스트 및 검증 결과
4. 남아 있는 문제
5. 추가로 확인이 필요한 사항
```

---

## 📌 최종 핵심 요약

|순위|기억해야 할 한 문장|
|---|---|
|🥉|**AI에게 직접 조절할 수 있는 도구까지 만들게 하라.**|
|🥈|**원하는 결과를 영상이나 이미지로 보여줘라.**|
|🥇|**불필요한 지침을 줄이고 검증 환경을 강화하라.**|

세 가지를 종합하면 **명확한 목표 + 시각적 레퍼런스 + 직접 조절 가능한 도구 + 자동화된 검증 환경**을 갖추는 것이 핵심입니다.