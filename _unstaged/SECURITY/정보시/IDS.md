## 4. 침입 탐지 시스템(IDS)
### 4-1. 정의와 분류

- IDS: 네트워크/시스템 활동을 감시하여
    - **악성 행위나 정책 위반을 탐지**하고
    - 관리 서버에 보고/알람을 보내는 시스템.
- 분류 1 – 어디를 보느냐:
    - **NIDS (Network-based IDS)**: 네트워크 상의 패킷을 감시.
    - **HIDS (Host-based IDS)**: 특정 호스트 내부의 파일, 프로세스, 로그 등을 감시.
- 분류 2 – 어떻게 판단하느냐:
    - **Signature-based**:
        - 알려진 공격 패턴(시그니처)와 매칭.
        - 정확하지만 **모르는(제로데이) 공격은 탐지 어려움**.
    - **Anomaly-based**:
        - “정상 트래픽의 통계적 패턴”을 학습해 두고,
        - 그와 **통계적으로 다르게 보이는 이상 징후**를 공격으로 판단.
        - 예: 갑자기 엄청난 트래픽 증가, 평소 없는 포트 스캔 패턴 등.

### 4-2. IDS 용어

- Alert/Alarm: 공격/이상 징후가 탐지됐다는 신호
- True Positive(TP): 실제 공격이고 알람도 올림
- False Positive(FP): 정상인데 알람이 뜸 (오탐)
- False Negative(FN): 공격인데 알람이 안 뜸 (미탐)
- True Negative(TN): 공격도 없고 알람도 없음
- Alarm filtering:
    - 너무 많은 알람 → 분석 인력 번아웃(교수님이 **alert fatigue**라고 강조)
    - FP를 줄이고 중요한 알람만 남기는 필터링이 중요.

### 4-3. HIDS → EDR로의 진화

- 예전 HIDS:
    - 시스템 파일‧실행 파일의 **해시 값(MD5/SHA-1)**을 저장,
    - 값이 바뀌면 “무결성 위반”으로 보고.
- 최근 경향:
    - **EDR(Endpoint Detection & Response)**가 HIDS를 대체하는 흐름.
    - 엔드포인트(PC, 서버)에 에이전트를 설치해
        - 악성 행위를 탐지하고(Detection),
        - 자동/반자동으로 격리·차단·포렌식까지 수행(Response).
    - 기존 백신보다 훨씬 넓은 범위(행동 분석, 네트워크 연결, 프로세스 트리 등)를 본다는 설명.

## 관련 문서

- [9. 네트워크 보안](9_Network_Security.md)

<div class="obsidian-links" style="display: none;">

[보안관제](../보안관제.md)

</div>
