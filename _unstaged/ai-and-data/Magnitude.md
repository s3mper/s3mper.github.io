# Magnitude란?

**Magnitude는 일반 개인용 PC에서도 대규모 언어 모델(LLM)을 실행할 수 있도록 개발된 오픈소스 AI 추론 엔진(Inference Engine)**입니다.

GPU의 VRAM뿐만 아니라 시스템 RAM과 SSD까지 활용하여 하드웨어의 메모리 용량 한계를 극복하는 것이 핵심입니다.

- 공식 홈페이지 [magnitude.dev](https://magnitude.dev)
- GitHub [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)
- 라이선스 Apache 2.0
- 지원 OS Windows, Linux, macOS

## 1. 기존 로컬 LLM의 문제점

일반적으로 LLM을 GPU에서 실행하려면 상당한 VRAM이 필요합니다.

|모델 크기|FP16 기준|4bit 양자화 기준|
|---|--:|--:|
|7B|14GB|3.5GB|
|14B|28GB|7GB|
|32B|64GB|16GB|
|70B|140GB|35GB|
|120B|240GB|60GB|
|671B|1,342GB|335.5GB|

※ 모델 가중치만 계산한 이론값이며 실제 실행에는 추가 메모리가 필요합니다.

예를 들어 RTX 4060 8GB를 사용한다면 70B 모델 전체를 GPU에 올리는 것은 어렵습니다.

Magnitude는 이러한 문제를 해결하기 위해 컴퓨터의 여러 메모리 계층을 활용합니다.

## 2. Magnitude의 동작 원리

```
              사용자 프롬프트
                     │
                     ▼
          ┌─────────────────────┐
          │  Magnitude Engine   │
          │  메모리 관리 및 최적화 │
          └──────────┬──────────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   ┌─────────┐  ┌─────────┐  ┌─────────┐
   │ GPU VRAM│  │   RAM   │  │   SSD   │
   │   8GB   │  │   32GB  │  │   1TB   │
   ├─────────┤  ├─────────┤  ├─────────┤
   │ 고속 연산 │  │ 모델 캐싱 │  │ 모델 저장 │
   │ 핵심 데이터│  │ 연산 지원 │  │ 필요시 로딩│
   └─────────┘  └─────────┘  └─────────┘
                     │
                     ▼
                  AI 응답
```

### 핵심 기술 ① MoE (Mixture of Experts)

MoE는 하나의 AI 모델 내부에 여러 전문가 신경망(Expert)을 두고, 토큰마다 필요한 전문가만 활성화하는 구조입니다.

예를 들어 전체 파라미터가 120B인 가상의 MoE 모델이 토큰당 6B만 활성화한다고 가정하겠습니다.

- 전체 모델 크기 120B
- 실제 토큰당 활성화되는 크기 6B
- 활성화 비율 5%

Magnitude는 이러한 특성을 활용하여 필요한 Expert를 RAM이나 SSD에서 불러오는 **Expert Streaming**을 지원합니다.

### 핵심 기술 ② 메모리 계층화

|구분|속도|용량|역할|
|---|---|---|---|
|VRAM|매우 빠름|작음|GPU 연산|
|RAM|빠름|중간|가중치 보관 및 캐싱|
|SSD|상대적으로 느림|큼|대규모 모델 저장 및 로딩|

### 핵심 기술 ③ 하드웨어 자동 최적화

- 사용자 하드웨어에 맞는 연산 커널 최적화
- 메모리 자동 구성
- KV Cache 관리
- 여러 AI 에이전트 간 Prefix Cache 공유

[공식 기술 설명](https://github.com/magnitudedev/magnitude#why-magnitude)

## 3. Ollama와의 차이점

|구분|Ollama|Magnitude|
|---|---|---|
|주요 목적|간편한 로컬 LLM 실행|제한된 하드웨어에서 대형 모델 실행|
|GPU 활용|지원|지원|
|CPU 및 RAM 활용|지원|지원|
|SSD Expert Streaming|주요 기능이 아님|핵심 기능|
|MoE 모델|지원|스트리밍 최적화에 중점|
|하드웨어 자동 설정|지원|지원|
|로컬 추론 비용|무료|무료|
|오픈소스|O|O|

특히 VRAM이나 RAM이 부족한 환경에서 대형 MoE 모델을 실행하려는 경우 Magnitude가 매력적인 선택지가 될 수 있습니다.

## 4. 장점과 한계

### 장점

- 고가의 GPU에 대한 의존도 감소
- 대형 오픈 모델 로컬 실행 가능
- 로컬 추론 시 API 토큰 비용 없음
- 내부 데이터 외부 전송 최소화 가능
- NVIDIA, AMD, Intel, Apple Silicon 지원
- Codex, OpenCode 등 AI 코딩 에이전트 연동 지원

### 한계

- SSD 접근이 많아지면 추론 속도 저하
- 모델 저장을 위한 충분한 디스크 공간 필요
- Dense 모델에서는 MoE 스트리밍의 이점이 제한적
- 하드웨어와 모델에 따라 성능 편차 발생

**대형 모델을 실행할 수 있다는 것과 쾌적한 속도로 사용할 수 있다는 것은 별개의 문제입니다.**

## 5. Windows 설치 방법

공식 홈페이지에서 Windows 설치 프로그램을 다운로드하거나 PowerShell에서 CLI를 설치할 수 있습니다.

```
irm https://magnitude.dev/install.ps1 | iex
```

공식 설치 스크립트를 다운로드하여 즉시 실행하는 명령어이므로 실행 전에 내용을 검토하는 것을 권장합니다.

[공식 설치 안내](https://github.com/magnitudedev/magnitude#get-started)

## 6. 보안 분야에서의 활용 가능성

정보보안 분야에서도 다음과 같이 활용할 수 있습니다.

|활용 분야|적용 예시|
|---|---|
|보안관제|SIEM 로그 분석 및 이상 징후 요약|
|악성코드 분석|디컴파일된 코드의 기능 설명|
|침해사고 대응|사고 로그 분석 및 보고서 작성|
|소스코드 보안|보안 코드 리뷰 및 개선안 작성|
|폐쇄망 AI|외부 API 없이 내부 AI 서비스 구축|
|RAG|사내 보안 정책 및 기술 문서 검색|

특히 민감한 로그나 내부 소스코드를 외부 AI 서비스에 전송하기 어려운 환경에서 활용 가치가 있습니다.

---

**한 줄 요약**

Magnitude는 GPU, RAM, SSD를 함께 활용하여 개인용 컴퓨터에서도 거대한 AI 모델을 구동할 수 있도록 하는 오픈소스 추론 엔진입니다. 특히 대형 MoE 모델 실행에 강점을 두고 있습니다.

## Magnitude 동작 원리

```mermaid
flowchart TD
    A["사용자 프롬프트"] --> B["Magnitude Inference Engine"]

    subgraph Engine["Magnitude Engine"]
        B --> C["하드웨어 자동 최적화"]
        C --> D["메모리 관리"]
        D --> E["MoE Expert Routing"]
    end

    subgraph Memory["메모리 계층"]
        F["GPU VRAM<br/>고속 연산 및 가중치 보관"]
        G["System RAM<br/>Expert 캐싱 및 보관"]
        H["NVMe SSD<br/>대규모 모델 저장"]
    end

    E --> F
    E --> G
    E --> H

    H -->|"Expert Streaming"| G
    G -->|"필요한 가중치 전송"| F

    F --> I["토큰 생성"]
    I --> J{"생성 완료?"}
    J -->|"No"| E
    J -->|"Yes"| K["AI 응답 반환"]

    style B fill:#2563eb,color:#fff
    style F fill:#16a34a,color:#fff
    style G fill:#d97706,color:#fff
    style H fill:#64748b,color:#fff
    style K fill:#7c3aed,color:#fff
```

## MoE Expert Streaming 원리

```mermaid
flowchart TD
    A["입력 토큰"] --> B["Router"]
    B --> C{"필요한 Expert 선택"}

    subgraph Experts["MoE Model"]
        D["Expert 1"]
        E["Expert 2"]
        F["Expert 3"]
        G["Expert 4"]
        H["Expert 5"]
        I["Expert N"]
    end

    C -->|"활성화"| D
    C -->|"활성화"| G
    C -.->|"비활성화"| E
    C -.->|"비활성화"| F
    C -.->|"비활성화"| H
    C -.->|"비활성화"| I

    D --> J["선택된 Expert 연산"]
    G --> J
    J --> K["가중합 및 결과 통합"]
    K --> L["다음 계층으로 전달"]

    style B fill:#2563eb,color:#fff
    style D fill:#16a34a,color:#fff
    style G fill:#16a34a,color:#fff
    style E fill:#e2e8f0,color:#64748b
    style F fill:#e2e8f0,color:#64748b
    style H fill:#e2e8f0,color:#64748b
    style I fill:#e2e8f0,color:#64748b
    style L fill:#7c3aed,color:#fff
```

두 다이어그램은 동작 원리를 이해하기 위해 단순화한 개념도입니다.

앞으로 다이어그램은 **Mermaid 형식**으로 작성하겠습니다.