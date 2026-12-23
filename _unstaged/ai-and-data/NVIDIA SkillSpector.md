**NVIDIA SkillSpector(스킬스펙터)**는 엔비디아가 공개한 오픈소스 AI 에이전트 스킬 보안 취약점 검사 도구입니다.

쉽게 말하면 **AI 에이전트용 백신 또는 보안 검사기**라고 이해하면 됩니다.

## 1. 왜 필요한가?

Codex, Claude Code 같은 AI 에이전트는 외부 스킬(Skill)을 설치해 기능을 확장할 수 있습니다.

하지만 악의적인 스킬을 설치하면 다음과 같은 문제가 발생할 수 있습니다.

- API Key 및 인증정보 탈취
- 개인정보 및 내부 소스코드 유출
- 악성 명령어 실행
- 프롬프트 인젝션
- 외부 서버로 데이터 무단 전송

SkillSpector는 이러한 위험 요소를 설치 전에 검사합니다.

## 2. 주요 기능

|검사 항목|설명|
|---|---|
|Prompt Injection|AI의 기존 지시를 무시하도록 유도하는 악성 지시 탐지|
|Data Exfiltration|민감정보 외부 유출 위험 탐지|
|Malicious Patterns|악성 코드 및 의심스러운 동작 탐지|
|Supply Chain Risk|소프트웨어 공급망 보안 위험 탐지|
|Vulnerability Detection|스킬 내부 보안 취약점 탐지|

## 3. 동작 방식

```
GitHub 등에서 외부 Skill 다운로드
              ↓
       NVIDIA SkillSpector
              ↓
     악성 지시 및 코드 분석
              ↓
       보안 위험 요소 보고
              ↓
      사용자가 설치 여부 결정
```

## 4. 보안 관점에서의 의미

기존 보안 도구와 비교하면 다음과 같습니다.

|도구|검사 대상|
|---|---|
|SonarQube|소스코드 품질 및 취약점|
|Trivy|컨테이너, 의존성 등|
|Semgrep|소스코드 보안 취약점|
|**SkillSpector**|**AI 에이전트 스킬 및 악성 프롬프트**|

특히 **AI 에이전트 공급망 보안(Agentic AI Supply Chain Security)** 분야와 밀접한 관련이 있습니다.

현재 사용 중인 Codex의 `SKILL.md` 기반 스킬도 검사 대상으로 활용할 수 있습니다. 다만 검사 결과만으로 안전성을 완전히 보장할 수는 없습니다.

### 공식 자료

- [NVIDIA SkillSpector GitHub](https://github.com/NVIDIA/SkillSpector)
- [NVIDIA 공식 사용 문서](https://docs.nvidia.com/skills/scanning-agent-skills)

보안 프로젝트 관점에서는 **AI 에이전트 스킬 취약점 분석 및 악성 스킬 탐지 시스템**을 구축할 때 참고하기 좋은 오픈소스입니다.

<div class="obsidian-links" style="display: none;">

[\[LLM\] Agent Skills의 구조와 Prompt·MCP의 차이](../../_posts/ai-and-data/ai/2026-05-07-agent-skills.md)

</div>
