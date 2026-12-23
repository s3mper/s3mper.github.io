**Cloudflare Code Mode**는 AI 에이전트가 여러 도구(Tool)를 활용하는 코드를 직접 작성하고, 이를 격리된 실행 환경에서 실행하도록 하는 기술입니다.

쉽게 말하면 **AI가 API를 하나씩 호출하던 작업을 코드로 작성해서 한 번에 처리하는 방식**입니다.

## 1. 기존 MCP와 Code Mode의 차이

예를 들어 AI에게 다음 작업을 요청한다고 가정해 봅시다.

> 모든 도메인을 조회하고, DNS 설정을 확인해서 프록시가 비활성화된 도메인만 알려줘.

### 기존 MCP 방식

```
AI → 도메인 목록 조회
AI ← 조회 결과
AI → 첫 번째 도메인 DNS 조회
AI ← 조회 결과
AI → 두 번째 도메인 DNS 조회
AI ← 조회 결과
...
AI → 결과 분석 및 응답
```

각 단계마다 AI가 개입하고 결과를 전달받습니다.

### Code Mode 방식

```
AI → 작업 수행 코드 생성
          ↓
    격리된 실행 환경
    ├─ 도메인 목록 조회
    ├─ 반복문으로 DNS 조회
    ├─ 조건에 맞는 데이터 필터링
    └─ 결과 반환
          ↓
AI ← 최종 결과
```

AI가 아래와 같은 코드를 생성해서 실행합니다. (개념 예시)

```
const domains = await getDomains();
const result = [];

for (const domain of domains) {
  const records = await getDNS(domain.id);

  result.push(
    ...records.filter(record => record.proxied === false)
  );
}

return result;
```

## 2. 핵심 구조

Cloudflare의 Code Mode 기반 MCP 서버는 두 가지 도구를 제공합니다.

|도구|역할|
|---|---|
|`search()`|필요한 API와 사용 방법 검색|
|`execute()`|AI가 작성한 JavaScript 코드 실행|

수많은 API 명세를 AI의 컨텍스트에 미리 넣을 필요가 없어집니다.

## 3. 장점

|구분|기존 MCP|Code Mode|
|---|---|---|
|도구 호출|개별 호출|코드로 일괄 처리|
|토큰 사용량|상대적으로 많음|절감 가능|
|LLM 호출 횟수|많음|감소 가능|
|반복문·조건문|AI가 단계별 판단|코드로 처리|
|중간 데이터|AI에 전달|실행 환경에서 처리|
|확장성|도구 증가에 따른 부담|대규모 API에 유리|

## 4. 보안 관점

Cloudflare는 AI가 생성한 코드를 **Dynamic Workers 기반의 격리된 실행 환경(Sandbox)**에서 실행합니다.

- 실행 환경 격리
- 네트워크 접근 제한 가능
- API 접근 권한 제어
- 인증정보의 직접 노출 최소화

다만 허용된 API를 통한 잘못된 작업이나 프롬프트 인젝션 위험까지 자동으로 해결되는 것은 아닙니다.

## 5. 한 줄 요약

**MCP가 AI와 외부 도구를 연결하는 표준이라면, Code Mode는 연결된 도구들을 AI가 프로그래밍 방식으로 효율적으로 사용하는 기술입니다.**

둘은 함께 사용할 수 있습니다.

공식 자료

- [Cloudflare – Code Mode 소개](https://blog.cloudflare.com/code-mode/)
- [Cloudflare – 1,000토큰으로 전체 API 제공하기](https://blog.cloudflare.com/code-mode-mcp/)

<div class="obsidian-links" style="display: none;">

[\[LLM\] Agent Skills의 구조와 Prompt·MCP의 차이](../../_posts/ai-and-data/ai/2026-05-07-agent-skills.md)

</div>
